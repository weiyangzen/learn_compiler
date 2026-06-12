# Research: sources/gcc/libgcc/config/nds32/isr-library/save_mac_regs.inc

## Purpose
Defines `SAVE_MAC_REGS`, which captures the NDS32 MAC/DX accumulator state during interrupt entry when the target implements DX registers.

## Important APIs/Data Structures
- `SAVE_MAC_REGS`: exported macro.
- `mfusr`: reads user special registers `d0.lo`, `d0.hi`, `d1.lo`, and `d1.hi` into general registers.
- `smw.adm`: pushes those four words as one contiguous stack block.
- Feature macro: `__NDS32_DX_REGS__`.

## Control Flow
If `__NDS32_DX_REGS__` is enabled, the macro reads the low/high halves of accumulators `d0` and `d1` into `r1` through `r4` and stores them to the stack. If DX registers are not present, the macro expands to nothing.

## Dependencies
- Hardware support for DX/MAC user registers.
- Matching restore logic that reloads the same four words in the complementary order.
- Availability of scratch general registers `r1` through `r4` at the macro expansion point.

## Integration Points
This macro is called from both full and partial ISR save sequences. It inserts a fixed optional block into the stack frame between user-special-register state and floating-point state.

## Risks
The save is conditional on a compile-time flag, so the main risk is configuration drift between save and restore compilation. Because it consumes scratch general registers, callers must ensure those registers are either already being saved or are otherwise disposable at that point in the prologue.

## Test/Build Signals
Assembly with and without `__NDS32_DX_REGS__` is the basic build signal. Real validation needs interrupt-path tests on DX-capable targets that manipulate the MAC accumulators before entry and compare them after return.
