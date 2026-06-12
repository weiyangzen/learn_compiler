# Research: sources/gcc/libgcc/config/arm/symbian-lib.h

## Purpose
This tiny header disables libgcc-side BPABI routine renaming for Symbian ARM builds because Symbian provides those ABI routines in a separate library.

## Important APIs/data structures
- Undefines `RENAME_LIBRARY`.
- Redefines `RENAME_LIBRARY(GCC_NAME, AEABI_NAME)` to an empty macro.

## Control flow
- Compile-time only: any subsequent include logic that would normally rename/export BPABI helpers through `RENAME_LIBRARY` becomes a no-op for Symbian configurations.

## Dependencies
- Depends on upstream build/include code using `RENAME_LIBRARY` as an extension point.
- Has no runtime dependencies.

## Integration points
- Prevents duplicate definitions of BPABI symbols in Symbian builds of libgcc.
- Works as a target-configuration override layered into the ARM libgcc assembly/header machinery.

## Risks
- Small but ABI-critical: removing or bypassing this override would likely create duplicate symbol or wrong-library ownership issues on Symbian.
- Because it is purely preprocessor-based, accidental include-order changes could nullify its effect.

## Test/build signals
- The comment explicitly documents the ownership split between libgcc and Symbian’s separate BPABI library.
- The absence of runtime code confirms this file is a build-policy hook, not an implementation unit.
