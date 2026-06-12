# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_fpu_regs.inc

## Purpose
This include fragment dispatches FPU-state restoration to the correct configuration-specific macro. It keeps the first-level ISR sources independent from the exact floating-point register-file size.

## Important APIs/Data Structures
The single API is `RESTORE_FPU_REGS`, which selects among configuration macros listed in RESTORE_FPU_REGS.

## Control Flow
There is no runtime branching. The preprocessor chooses `RESTORE_FPU_REGS_00`, `_01`, `_02`, or `_03` based on which NDS32 FPU configuration macro is defined.

## Dependencies
It depends on the variant include files being present and on the build system defining exactly one of the recognized FPU configuration symbols.

## Integration Points
Higher-level restore macros such as `RESTORE_ALL` expand this dispatcher instead of naming one FPU layout directly.

## Risks
Misconfigured builds can restore the wrong number of floating-point registers or none at all. That kind of bug only appears on configurations that actually use the affected FPU profile.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
