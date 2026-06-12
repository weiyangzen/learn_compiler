# Research: sources/gcc/libgcc/config/nds32/isr-library/save_fpu_regs_02.inc

## Purpose
Defines `SAVE_FPU_REGS_02`, the concrete floating-point register save sequence for NDS32 FPU configuration 02. It pushes the implemented double-precision register bank onto the interrupt stack frame.

## Important APIs/Data Structures
- `SAVE_FPU_REGS_02`: exported macro.
- `fsdi.bi`: floating-point store with base update, used to push each `fd` register pair.
- `$sp`: stack pointer adjusted before and after the save loop.
- Floating-point register range: `fd0` through `fd15`.

## Control Flow
The macro subtracts 8 bytes from `sp`, stores each floating-point register from the highest implemented register down to `fd0` using `fsdi.bi`, then adds 8 bytes back to `sp`. The extra leading subtraction and trailing addition preserve the alignment convention expected by the surrounding stack frame while the auto-decrementing stores push 8-byte slots per register.

## Dependencies
- Selected indirectly by `SAVE_FPU_REGS` when `NDS32_EXT_FPU_CONFIG_2` is defined.
- Matching restore-side logic elsewhere in the ISR library must pop the same register range in reverse.
- NDS32 FPU store instruction support.

## Integration Points
This macro is pulled into the common ISR prologues through `SAVE_FPU_REGS`. It contributes a fixed-size extension block whose size depends on the configured FPU profile and therefore affects the complete interrupt-frame layout.

## Risks
The stack layout is extremely sensitive to the exact register count. Any disagreement with the restore-side macro or with the target’s real FPU profile will corrupt the saved frame. Because the macro saves from the highest register downward, edits that change the order would also require synchronized restore changes.

## Test/Build Signals
The useful build signal is successful assembly with the matching FPU profile macro enabled. Runtime validation requires interrupt-entry tests on hardware or simulation that touches `fd0` through `fd15` and confirms they survive an ISR round trip.
