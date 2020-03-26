Welcome to the llvm-project wiki:

==== **Windows SEH Support in LLVM**  ====

**INTRODUCTION**

An exception is an event that occurs during the execution of a program. It requires the execution of code outside the normal flow of control. There are two kinds of exceptions: hardware exceptions and software exceptions. Hardware exceptions are initiated by the CPU, such as division by zero or an attempt to access an invalid memory address. Software exceptions are initiated explicitly by applications or the operating system. Windows SEH (Structured exception handling) is a mechanism for handling both hardware and software exceptions. 
Windows C++ Exception Handling is almost fully supported in LLVM. Detailed design and new FuncletPad IR can be seen in https://llvm.org/docs/ExceptionHandling.html#exception-handling-using-the-windows-runtime.  
However, for SEH, LLVM today is missing two major features. 
This project intents to extend current model to achieve two missing features.     
1.	Local Unwind (AKA: Jumping out of _finally)
2.	Hardware Exception Handling (AKA: MSVC++ option -EHa) 

**LOCAL UNWIND**

In Windows SEH when a goto statement (or whatever statement, like break/continue/leave/return, that changes control flow) in a _finally targeting a label outside of the _finally clause, a “local-unwind” must be triggered to properly invoke _finally clauses alone the path from the goto statement to the target label.  Since _finally clause can be executed in either “normal execution path” as well as “exception path”, the _local_unwind can take place in both paths too.  
Let’s demonstrate all possible paths in the following example.  

    try
    {
      try {
        try
        {
          /* set counter = 1 */
          Counter += 1;
          if (ex)
            RtlRaiseException(&ExceptionRecord);
        }
        finally
        {
          Counter += 1;
          if (abnormal_termination()) {
            printf(" inner finally: exception path \n\r");
          }
          else {
            printf(" inner finally: normal path \n\r");
          }
          if (lu) {
            printf(" inner finally: local unwind \n\r");
            goto t10;
          }
          printf(" inner finally: normal return \n\r");
        }
      }
      finally {
        Counter += 1;
        printf(" outer finally: \n\r");
      }
    }
    except(Counter)
    {
      /* set counter = 3 */
      printf(" except handler: \n\r");
      Counter += 1;
    }
    printf(" after outer try_except: \n\r");
  t10:;

* Normal execution (ex is false), normal return (lu is false): both _finallys are executed normally, but _except_handler should not be executed.  Output is:
>  inner finally: normal path:   
>  inner finally: normal return:   
>  outer finally:   
>  after outer try_except:

* Normal execution (ex is false), local-unwind (lu is true): both _finallys are executed, due  to local-unwind, control jumps to $t10, “after outer try_except” is not printed.

>  inner finally: normal path:   
>  inner finally: local unwind:  
>  outer finally:   

* Exception execution (ex is true), normal return (lu is false): Windows runtime found the handler. It invokes inner _finally and outer _finally, then except-handler and jump to continue address, end of outer-try.

>  inner finally: exception path:   
>  inner finally: normal return:   
>  outer finally:   
>  except handler:   
>  after outer try_except:

* Exception execution (ex is true), local-unwind (lu is true):  Windows runtime found the handler. It invokes inner _finally where _local_unwind is kicked off.  It unwinds to outer _finally then jump to target label, $t10.  Again, “after outer try_except” is not printed.

>  inner finally: exception path:  
>  inner finally: local unwind:  
>  outer finally:   

To perform local unwind, Windows provides a _local_unwind() runtime function that requires two input parameters: the target label address and the stack frame.  Note that the 2nd parameter is ‘Establisher’s stack pointer, not a frame-pointer/base-pointer.  With that all we need is to turn a goto statement into a _local_unwind() invoke.  Since the target label is beyond function (_funclet) boundary, the target label must also be declared as a static global label (a MCSymbol in LLVM) that need be fixed up by Linker.  

**IR modeling for Optimizer:**

While transferring a goto statement into a runtime function call/invoke is straight forward, another more complicate issue is how to model _local_unwind in IR so that Optimizer can see its control flows.  In #2 case of above example, the control flowing from normal execution inner _finlly, passing through outer _finally, and landing in $t10 cannot be represented by LLVM IR today.  Similarly in #4, the control starting from RtlRaiseException() passing through both _finally funclets then landing in $t10 was not seen. 
 
To precisely represent _local_unwind flow, our proposed solution is:

* Add one more catchpad/catchret pair that forwards control to local_unwind target. I.e.,  this extra Catchpad is the reentrance point for the _local_unwind() runtime.
* This catchpad address is used to pass to _local_unwind() runtime, instead of the original goto target address.
* The local_unwind catchpad will be handled the same way as  _except-handler; it will not become a funclet, instead it’s demoted to a normal label in parent function.
* During LLVM BE code-gen and code layout pass, the Catchpad (local_unwind dispatching) block must be assigned the same EH state as the original goto target so that the local unwinding can be correctly landing at the right EH scope.  

For example, the IR of above example today is briefly listed below.  

***
> define dso_local i32 @main() #0 personality i8* bitcast (i32 (...)* @__C_specific_handler  
>    ..  
> %28 = invoke i32 bitcast (i32 (...)* @RtlRaiseException to  
>          to label %29 unwind label %35,   
> ; <`label`>:29:                                     ; preds = %27  
>   br label %30, 
>  
> ; <`label`>:30:                                     ; preds = %29, %15  
>   %31 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 0, i8* %31) #7  
>           to label %32 unwind label %39,   
>  
> ; <`label`>:32:                                     ; preds = %30  
>   %33 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 0, i8* %33) #7  
>           to label %34 unwind label %43,   
>  
> ; <`label`>:34:                                     ; preds = %32  
>   br label %53,   
>  
> ; <`label`>:35:                                     ; preds = %27  
>   %36 = cleanuppad within none [],   
>   %37 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 1, i8* %37) #7 [ "funclet"(token %36) ]  
>           to label %38 unwind label %39,   
>  
> ; <`label`>:38:                                     ; preds = %35  
>   cleanupret from %36 unwind label %39,   
>  
> ; <`label`>:39:                                     ; preds = %38, %35, %30  
>   %40 = cleanuppad within none [],   
>   %41 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 1, i8* %41) #7 [ "funclet"(token %40) ]  
>           to label %42 unwind label %43,   
>  
> ; <`label`>:42:                                     ; preds = %39  
>   cleanupret from %40 unwind label %43,  
>  
> ; <`label`>:43:                                     ; preds = %42, %39, %32  
>   %44 = catchswitch within none [label %45] unwind to caller,  
>  
> ; <`label`>:45:                                     ; preds = %43  
>   %46 = catchpad within %44 [i8* bitcast (i32 (i8*, i8*)* @"?filt@0@main@@" to i8*)],  
>   catchret from %46 to label %47,  
>  
> ; <`label`>:47:						   ; preds = %45  
> //  except handler block  
>     ..                                 
>   br label %53, !dbg !155  
>  
> ; <`label`>:53:                                     ; preds = %47, %34  
> // after outer _try block  
>      .. 
>   br label %56, !dbg !156  
>  
> ; <`label`>:t10:   
>    ..
>    ..  

> define internal void @"?fin@0@main@@"(i8, i8* %1) #2 {  
>    ..  
>   %2 = blockaddress($main, $t10)  
>   call void @"?local_unwind@@"(i8* %1, i8* %2)  
***
The new IR is illustrated below. Changes are highlighted in **bold**:

***
> define dso_local i32 @main() #0 personality i8* bitcast (i32 (...)* @__C_specific_handler  
>    ..  
> %28 = invoke i32 bitcast (i32 (...)* @RtlRaiseException to  
>           to label %29 unwind label %35,   
> ; <`label`>:29:                                     ; preds = %27  
>   br label %30,   
> 
> ; <`label`>:30:                                     ; preds = %29, %15  
>   %31 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 0, i8* %31) #7  
>           to label %32 unwind label %39,   
> 
> ; <`label`>:32:                                     ; preds = %30  
>   %33 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 0, i8* %33) #7  
>           to label %34 unwind label %43,   
> 
> ; <`label`>:34:                                     ; preds = %32  
>   br label %53,  
> 
> ; <`label`>:35:                                     ; preds = %27  
>   %36 = cleanuppad within none [],   
>   %37 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 1, i8* %37) #7 [ "funclet"(token %36) ]  
>           to label %38 unwind label %39,   
> 
> ; <`label`>:38:                                     ; preds = %35  
>   cleanupret from %36 unwind label %39,   
> 
> ; <`label`>:39:                                     ; preds = %38, %35, %30  
>   %40 = cleanuppad within none [],   
>   %41 = call i8* @llvm.localaddress(),   
>   invoke void @"?fin@0@main@@"(i8 1, i8* %41) #7 [ "funclet"(token %40) ]  
>           to label %42 unwind label %43,   
> 
> ; <`label`>:42:                                     ; preds = %39  
>   cleanupret from %40 unwind label %43,   
> 
> ; <`label`>:43:                                     ; preds = %42, %39, %32  
>   %44 = catchswitch within none [label %45, **label %60**] unwind to caller,   
> 
> ; <`label`>:45:                                     ; preds = %43  
>   %46 = catchpad within %44 [i8* bitcast (i32 (i8*, i8*)* @"?filt@0@main@@" to i8*)],  
>   catchret from %46 to label %47,   
> 
> ; **<`label`>:60:                                     ; preds = %43**  
>   **%61 = catchpad within %44** [i8* bitcast (i32 (i8*, i8*)* @"?IsLocalUnwind@0@main@@" to i8*)]  
>   **catchret from %61 to label %t10**  
> 
> ; <`label`>:47:						   ; preds = %45  
> //  except handler block  
>     ..                                   
>   br label %53,   
> 
> ; <`label`>:53:                                     ; preds = %47, %34  
> // after outer _try block  
>      ..   
>   br label %56,   
> 
> ; <`label`>:t10:   
>    ..
>    ..  

> define internal void @"?fin@0@main@@"(i8, i8* %1) #2 {  
>    ..  
>   %2 = blockaddress($main, **%60**)  
>   call void @"?local_unwind@@"(i8* %1, i8* %2)  
***

