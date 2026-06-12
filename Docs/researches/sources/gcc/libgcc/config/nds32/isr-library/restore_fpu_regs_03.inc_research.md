# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_fpu_regs_03.inc

## Purpose
This include fragment defines the FPU restore sequence for NDS32 config 3. It reloads floating-point registers fd0-fd31 from the interrupt stack frame.

## Important APIs/Data Structures
The relevant API is the configuration-specific `RESTORE_FPU_REGS_*` macro. The saved-state layout is an ordered series of 8-byte slots consumed by `fldi.bi` loads.

## Control Flow
The macro is pure straight-line restore code: it repeatedly loads one floating-point register and advances the stack pointer after each load.

## Dependencies
It depends on the matching save-side macro having pushed registers in the same order and slot width.

## Integration Points
The generic `RESTORE_FPU_REGS` dispatcher expands this macro when the build selects the matching FPU profile.

## Risks
The sequence is repetitive and therefore maintenance-prone. A single missing or reordered load would silently corrupt floating-point state on interrupt return.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
