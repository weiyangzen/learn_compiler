# Research: sources/gcc/libgcc/config/rs6000/crtrestvr.S

## Purpose
Provides chained restore helpers for nonvolatile Altivec vector registers `v20`-`v31`.

## Important APIs/data structures
- Exports hidden `_restvr_20` through `_restvr_31`.
- Forces `__ALTIVEC__` and includes `ppc-asm.h`.

## Control flow
- Each entry issues one `lvx` restore from fixed offsets and falls through to the later entries before returning.

## Dependencies
- Requires Altivec-capable assembly support and ABI-prescribed vector save layout.

## Integration points
- Used by generated PowerPC code that needs out-of-line vector restore sequences.

## Risks
- Vector save-area offsets and fallthrough ordering are ABI-critical.

## Test/build signals
- Build should ensure Altivec instruction assembly succeeds; runtime tests should save/restore subsets of callee-saved vector registers.

