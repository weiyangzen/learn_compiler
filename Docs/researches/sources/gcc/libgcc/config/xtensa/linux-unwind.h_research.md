# Research: sources/gcc/libgcc/config/xtensa/linux-unwind.h

## Purpose
This header adds Xtensa/Linux-specific fallback unwinding for signal frames. It lets libgcc recognize an `rt_sigreturn` trampoline and reconstruct saved register state even when normal unwind metadata is unavailable.

## Important APIs/Data Structures
The key API is the macro `MD_FALLBACK_FRAME_STATE_FOR`, which binds the unwinder to `xtensa_fallback_frame_state`. Important structures are the local `struct rt_sigframe`, Linux `sigcontext`/`ucontext_t`, and the `_Unwind_FrameState` fields that are filled in differently for windowed and CALL0 ABIs.

## Control Flow
`xtensa_fallback_frame_state` begins by checking the bytes at `context->ra` against the encoded Xtensa instruction sequence for `movi a2, __NR_rt_sigreturn; syscall`. If the bytes do not match, it returns `_URC_END_OF_STACK`.

For the windowed ABI, it treats `context->sp` as the `rt_sigframe`, points `fs->signal_regs` at `sc->sc_a`, and computes `fs->signal_ra`, with a special case for signals that arrived just before an `ENTRY` instruction. For the CALL0 ABI, it uses `context->cfa` as the frame base, sets CFA rules and saved-register offsets for 16 general registers plus the alternate return column, marks `signal_frame`, and returns `_URC_NO_REASON`.

## Dependencies
The header depends on Linux libc headers `<signal.h>` and `<sys/ucontext.h>`, Xtensa ABI macros, and internal unwinder types such as `_Unwind_Context`, `_Unwind_FrameState`, and `__LIBGCC_DWARF_ALT_FRAME_RETURN_COLUMN__`. It is disabled entirely when `inhibit_libc` is defined.

## Integration Points
This file is consumed by the Xtensa unwinder as machine-dependent fallback logic. It integrates with the Linux kernel's signal-frame layout and with libgcc's generic DWARF unwinding machinery.

## Risks
The signal-frame detection is intentionally brittle because it matches raw instruction bytes, so changes in trampoline encoding or ABI conventions would break unwinding. The windowed-ABI special case around `ENTRY` also depends on precise understanding of saved return-address encoding and processor status bits.

## Test/Build Signals
The `#ifndef inhibit_libc` guard and the `#error Unsupported Xtensa ABI` branch are explicit build signals. Real validation requires signal-delivery unwinding tests for both Xtensa ABI modes on Linux.
