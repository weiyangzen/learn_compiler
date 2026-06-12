# Research: sources/gcc/libgcc/config/i386/sol2-unwind.h

## Purpose
Provides Solaris-specific fallback frame-state recovery when DWARF unwinding crosses a kernel-installed signal trampoline on i386 or x86-64 and no normal unwind entry exists for that frame.

## Important APIs/Data Structures
Exports `MD_FALLBACK_FRAME_STATE_FOR` as either `x86_64_fallback_frame_state` or `x86_fallback_frame_state`. Both interpret `ucontext_t`, `mcontext_t`, `struct frame`, and the internal `_Unwind_FrameState` layout.

## Control Flow
Each helper pattern-matches machine code around `context->ra` to detect Solaris `__sighndlr`. Once matched, it walks stack frames or handler arguments to locate the saved `ucontext`, derives a new CFA from the saved stack pointer, records saved register offsets, sets the return-address column, and marks signal frames when appropriate.

## Dependencies
Depends on Solaris headers `<ucontext.h>` and `<sys/frame.h>` plus the libgcc DWARF2 unwinder structures supplied by the including file.

## Integration Points
Integrated as the x86 Solaris fallback hook for libgcc unwinding, bridging kernel signal delivery back into GCC exception handling and backtracing.

## Risks
It hard-codes instruction byte patterns and stack-layout expectations. Solaris libc or signal-trampoline changes could break detection or restore incorrect registers.

## Test/Build Signals
Build signals are architecture-conditional compilation and successful inclusion in Solaris libgcc. Runtime validation comes from unwinding across signal handlers, including SIGFPE corner cases on i386.
