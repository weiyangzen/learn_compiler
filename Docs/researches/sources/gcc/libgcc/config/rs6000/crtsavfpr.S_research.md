# Research: sources/gcc/libgcc/config/rs6000/crtsavfpr.S

## Purpose
Provides chained save helpers for nonvolatile floating-point registers on rs6000.

## Important APIs/data structures
- Exports `_savefpr_14` through `_savefpr_31`.
- Uses `ppc-asm.h` and CFI wrappers.

## Control flow
- Each label stores one FPR to a fixed `r11`-relative slot and falls through to save the rest before returning.

## Dependencies
- Includes `ppc-asm.h`.

## Integration points
- Called from compiler-generated prolog code when out-of-line FPR save sequences are preferable.

## Risks
- Stack offsets and label ordering must remain ABI-stable.

## Test/build signals
- Validate by generating code that saves only trailing subsets of nonvolatile FPRs.

