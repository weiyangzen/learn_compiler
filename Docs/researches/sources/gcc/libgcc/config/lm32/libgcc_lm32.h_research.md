# Research: sources/gcc/libgcc/config/lm32/libgcc_lm32.h

## Purpose
This header is the local type-and-prototype contract for LM32 integer libgcc helpers.

## Important APIs/Data Structures
- It defines `UQItype`, `SItype`, and `USItype` with GCC machine modes appropriate for the LM32 runtime helpers.
- It declares `__mulsi3`, `__udivmodsi4`, `__divsi3`, `__modsi3`, `__udivsi3`, and `__umodsi3`.

## Control Flow
- There is no runtime control flow; the header simply standardizes the signatures and integer widths that the LM32 C helpers share.
- Consumers include both the helper implementations themselves and any C code that needs prototypes for cross-calls between those helpers.

## Dependencies
- The file depends on GCC's `mode` attribute support.
- It intentionally avoids pulling in broader target headers, keeping the helper sources lightweight and self-contained.

## Integration Points
- This header binds together the LM32 helper implementations so their C-level calls agree on widths and signedness.
- It is the narrow interface layer between LM32-specific libgcc code and the generic compiler/runtime world.

## Risks
- A wrong machine mode here would silently skew ABI expectations across every C helper in the LM32 runtime subset.
- Because assembly entry points are not declared here, maintaining consistency between assembly and C halves still requires manual care.

## Test/Build Signals
- The main signal is compilation success of the LM32 C helper files that include this header.
- Type-width regressions would typically surface as wrong arithmetic results or ABI mismatches in target runtime tests.
