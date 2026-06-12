# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_mac_regs.inc

## Purpose
This include fragment restores NDS32 DSP MAC accumulator state when those extension registers are present. It is one component of the larger interrupt-context restore path.

## Important APIs/Data Structures
The macro `RESTORE_MAC_REGS` is conditional on RESTORE_MAC_REGS. When enabled, it pops four general registers from the stack and writes them back into `d0.lo`, `d0.hi`, `d1.lo`, and `d1.hi` user registers.

## Control Flow
There is no runtime branching beyond the compile-time `__NDS32_DX_REGS__` guard. The active path is a short straight-line stack pop followed by four `mtusr` writes.

## Dependencies
It depends on the save-side MAC macro using the same stack layout and on the target build enabling the DX register extension.

## Integration Points
Macros such as `RESTORE_ALL` call into this fragment while reconstructing full interrupt context.

## Risks
Extension-state restore bugs are easy to miss because they only affect code using the DSP accumulators across interrupts. The conditional compile guard also means many builds never exercise this path.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
