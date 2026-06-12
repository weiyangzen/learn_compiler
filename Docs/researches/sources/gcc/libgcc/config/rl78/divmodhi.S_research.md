# Research: sources/gcc/libgcc/config/rl78/divmodhi.S

## Purpose
This file provides 16-bit signed and unsigned divide/modulo helpers for RL78, with different implementations depending on available hardware divide support.

## Important APIs/Data Structures
- Exported helpers:
  - `___divhi3`, `___modhi3`
  - `___udivhi3`, `___umodhi3`
- Three implementation families selected by target macros:
  - `__RL78_MUL_G14__`: uses `divhu`.
  - `__RL78_MUL_G13__`: drives the multiply/divide peripheral via memory-mapped registers `MDAL`, `MDAH`, `MDBL`, `MDBH`, `MDCL`, `MDCH`, `MDUC`.
  - `__RL78_MUL_NONE__`: software generic division template `__generic_hidiv` / `__generic_himod`.

## Control Flow
- G14 path normalizes operand signs in software, disables interrupts around `divhu`, then negates quotient/remainder as needed.
- G13 path configures the peripheral, loads operands into hardware registers, polls the `DIVST` bit in `MDUC`, and reads quotient or remainder back; signed operations negate operands/results around the hardware divide.
- No-hardware path uses a restoring-division template that aligns the denominator by shifting, then subtracts and shifts down while tracking quotient bits.
- Signed wrappers in the no-hardware path temporarily negate stack operands, call the unsigned core, then restore operands and fix the sign of the result.

## Dependencies
- Depends on `vregs.h`.
- Hardware-backed paths depend on RL78-specific divide instructions or peripheral register semantics.

## Integration Points
- Core HImode divide/mod runtime for RL78 code generation.
- Macro-controlled structure ensures one source works across RL78 subfamilies with different hardware support.

## Risks
- Interrupt masking around hardware divide is mandatory per comments; removing it risks silicon errata exposure.
- The G13 register addresses intentionally follow silicon, not documentation, which is a maintenance hazard.
- Stack operand mutation in the software path requires careful restore logic.

## Test/Build Signals
- Important signals include signed/unsigned divide and modulo edge cases across all three hardware configurations, plus divide-by-small and negative-operand behavior.
