# Research: sources/gcc/libgcc/config/nds32/linux-unwind.h

## Purpose
This header provides fallback DWARF unwinding logic for NDS32 Linux signal frames when normal `.eh_frame` data is unavailable.

## Important APIs/Data Structures
The key entry is `nds32_fallback_frame_state`, wired through `MD_FALLBACK_FRAME_STATE_FOR`. It defines a local `_rt_sigframe` layout matching the kernel and walks `struct sigcontext` inside `ucontext_t`. The code populates `_Unwind_FrameState` register locations using the `NDS32_PUT_FS_REG` macro.

## Control Flow
The function checks alignment of `context->ra`, verifies the signal trampoline by matching the `RT_SIGRETURN` instruction word, then locates the saved machine context through the runtime signal frame. It computes a new CFA from the saved sigcontext address, marks general registers, frame/global/link pointers, stack pointer, and saved PC as restored from offsets relative to the new CFA, and finally marks the frame as a signal frame.

## Dependencies
It depends on Linux `signal.h`, `asm/unistd.h`, `sys/ucontext.h`, the kernel's signal frame layout, and libgcc's internal unwind structures. The file explicitly rejects big-endian force-unwind handling with `#error`.

## Integration Points
The unwinder calls this fallback hook from `uw_frame_state_for()` when normal FDE lookup fails, allowing exceptions or backtraces to cross a signal handler trampoline on NDS32 Linux.

## Risks
The implementation is tightly coupled to kernel instruction encodings and userspace context layout. It currently only supports little-endian signal unwinding, so big-endian targets are intentionally unsupported. Any kernel-side layout change would silently break unwinding through signals.

## Test/Build Signals
Signals include successful inclusion only when libc headers are available, plus runtime exception/backtrace tests that cross a signal handler and confirm restored PC/SP/register state. Kernel or libc mismatches would typically appear as `_URC_END_OF_STACK` at the signal trampoline.
