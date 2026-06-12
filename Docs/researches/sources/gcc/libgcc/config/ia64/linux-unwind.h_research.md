# Research: sources/gcc/libgcc/config/ia64/linux-unwind.h

## Purpose
Implements IA-64 Linux fallback and unwind-ABI-specific frame handling for signal trampolines when normal unwind descriptors are missing or need ABI-specific adjustment.

## Important APIs/Data Structures
Defines `MD_FALLBACK_FRAME_STATE_FOR` as `ia64_fallback_frame_state` and `MD_HANDLE_UNWABI` as `ia64_handle_unwabi`. It uses `struct sigcontext`, a local `sigframe` layout, and helpers such as `ia64_rse_num_regs`, `ia64_rse_skip_regs`, and `ia64_copy_rbs`.

## Control Flow
The fallback handler checks whether `context->rp` points into the Linux gate area used for signal trampolines. If so, it recovers the saved sigcontext, repoints scratch-register locations, restores preserved application and branch-register locations, repairs the alternate register backing store if one was active, recomputes BSP, and synthesizes saved locations for RP and PFS. The ABI handler performs a similar reconstruction for frames already marked as Linux signal trampolines by unwind ABI metadata.

## Dependencies
Depends on glibc 2.3+ signal/ucontext layout and on internal IA-64 unwinder helpers from `unwind-ia64.c`.

## Integration Points
Integrated as the Linux MD extension layer for the generic IA-64 unwinder. It is essential for exception propagation across asynchronous signal delivery.

## Risks
The code is tightly bound to glibc signal-frame layout and IA-64 register-stack engine behavior. Kernel or libc layout drift would corrupt resumed unwind state.

## Test/Build Signals
Build signals are the glibc version guard and successful compilation on IA-64 Linux. Runtime validation comes from correct backtraces and exception propagation through signal trampolines.
