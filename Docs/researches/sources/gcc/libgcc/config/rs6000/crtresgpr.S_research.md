# Research: sources/gcc/libgcc/config/rs6000/crtresgpr.S

## Purpose
Provides chained helper entry points to restore nonvolatile general-purpose registers on 32-bit rs6000.

## Important APIs/data structures
- Exports `_restgpr_14` through `_restgpr_31`.
- Uses `ppc-asm.h` and CFI metadata.

## Control flow
- Each entry loads one saved GPR from the `r11`-relative frame and falls through to restore the rest before returning.

## Dependencies
- Includes `ppc-asm.h`.

## Integration points
- Supports ABI-compliant epilog generation and helper-call insertion by GCC.

## Risks
- Like the FPR restore chain, the exact fallthrough layout is externally consumed and must remain stable.

## Test/build signals
- Validate via generated code that restores different starting registers and through unwind table inspection.

