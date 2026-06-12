# Research: sources/gcc/libgcc/config/rs6000/crtsavgpr.S

## Purpose
Provides chained save helpers for nonvolatile general-purpose registers on 32-bit rs6000.

## Important APIs/data structures
- Exports `_savegpr_14` through `_savegpr_31`.
- Uses `ppc-asm.h` and CFI macros.

## Control flow
- Each entry stores one GPR to a fixed save slot relative to `r11` and falls through to the remainder of the chain.

## Dependencies
- Includes `ppc-asm.h`.

## Integration points
- Used by GCC-generated prologs that spill subsets of nonvolatile GPRs via helper calls.

## Risks
- ABI coupling is high because callers rely on label offsets within one linear instruction stream.

## Test/build signals
- Generated code inspection and basic call/return correctness across varied callee-saved register sets are the main signals.

