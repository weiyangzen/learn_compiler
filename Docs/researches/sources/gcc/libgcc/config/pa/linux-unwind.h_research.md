# Research: sources/gcc/libgcc/config/pa/linux-unwind.h

## Purpose
This header provides fallback unwinding support for PA Linux signal frames, compensating for kernel and glibc quirks around signal trampolines.

## Important APIs/Data Structures
The main hook is `pa32_fallback_frame_state` via `MD_FALLBACK_FRAME_STATE_FOR`. It uses `pa32_read_access_ok` to probe memory safely, defines a local `rt_sigframe`, and maps saved `sigcontext` general, floating-point, SAR, and return-address state into `_Unwind_FrameState`.

## Control Flow
The function aligns `context->ra` to search for known trampoline positions used by several kernel versions, with separate offsets for old and corrected layouts. If the normal aligned search fails, it falls back to alternate-signal-stack heuristics. After validating the four-word `rt_sigreturn` sequence, it computes the signal-frame address, extracts the saved context, rebuilds the CFA from saved stack pointer register 30, populates general and floating-point register save locations, and marks the frame as a signal frame with the alternate return column.

## Dependencies
It depends on Linux `signal.h` and `sys/ucontext.h`, PA `proberi`, libgcc unwinder internals, and detailed knowledge of PA Linux kernel trampoline encodings across versions.

## Integration Points
The generic unwinder uses this hook when normal FDE lookup fails, allowing exceptions and backtraces to cross PA Linux signal handlers even when the trampoline code has no unwind metadata.

## Risks
The implementation carries compatibility logic for multiple buggy or changing kernel layouts, which makes it inherently fragile. A future kernel or glibc change in trampoline placement or sigcontext layout could invalidate the heuristics and stop unwinding at signals.

## Test/Build Signals
Signals include successful builds when libc headers are present and runtime unwinding tests across standard and alternate signal stacks on the supported kernel variants. Failures typically appear as premature end-of-stack at the signal trampoline.
