# Research: sources/gcc/libgcc/config/rs6000/darwin-asm.h

## Purpose
Defines macro abstractions that let Darwin PowerPC assembly sources share one code path across 32-bit and 64-bit variants.

## Important APIs/data structures
- Provides `MODE_CHOICE`, instruction aliases such as `lg`, `stg`, `lgx`, `stgx`, and constants like `GPR_BYTES`, `LOG2_GPR_BYTES`, and `SAVED_LR_OFFSET`.

## Control flow
- No runtime flow; the header selects instruction mnemonics, widths, and frame offsets at assembly time based on `__ppc64__`.

## Dependencies
- Included by several Darwin assembly helpers in this subset.

## Integration points
- Central compatibility layer for Darwin save/restore helpers, trampolines, and world-save routines.

## Risks
- A wrong macro here propagates into many assembly files and can break frame layout or register save/restore conventions globally.

## Test/build signals
- The main signal is successful assembly of all Darwin PowerPC sources in both 32-bit and 64-bit modes.

