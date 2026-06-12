# Research: sources/gcc/libgcc/config/mips/linux-unwind.h

## Purpose
This header teaches the DWARF2 unwinder how to recover register state from MIPS Linux signal frames. It is the target-specific fallback when normal unwind metadata is not available for a signal trampoline.

## Important APIs/Data Structures
The core routine is `mips_fallback_frame_state` and it reconstructs state using a private `_sig_ucontext_t` copy plus Linux `sigcontext` layouts from <signal.h>, <sys/syscall.h>. It fills `_Unwind_FrameState` entries for all general registers and the alternate return column.

## Control Flow
The unwinder first rejects MIPS16 or microMIPS PCs, then inspects the instruction words at the return address to distinguish `sigreturn` from `rt_sigreturn`. Once it recognizes a trampoline, it locates the saved `sigcontext`, computes the CFA delta, marks every register as saved at an offset, and synthesizes the special return-address value the MIPS unwinder expects.

## Dependencies
It depends on Linux signal ABI headers, libgcc unwind internals, and exact syscall-number encodings. The code is also sensitive to O32 big-endian slot layout adjustments.

## Integration Points
The generic unwinder includes this header through `MD_FALLBACK_FRAME_STATE_FOR`. C++ exception propagation and backtracing through signal handlers depend on this target hook being correct.

## Risks
Signal-frame unwinding is brittle because it matches live kernel ABI details. If the trampoline encoding or frame layout changes, unwinding fails only in exceptional control-flow paths, which are notoriously under-tested.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
