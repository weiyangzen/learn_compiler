# Research: sources/gcc/libgcc/config/rs6000/crtresfpr.S

## Purpose
Provides chained helper entry points to restore nonvolatile floating-point registers on rs6000.

## Important APIs/data structures
- Exports hidden entry points `_restfpr_14` through `_restfpr_31`.
- Uses `ppc-asm.h` macros and DWARF CFI annotations.

## Control flow
- Each entry restores one floating-point register from a fixed stack offset and falls through to subsequent restores, ending with `blr`.

## Dependencies
- Includes `ppc-asm.h`.
- Assumes the ABI save area is addressed relative to `r11`.

## Integration points
- Used by compiler-generated prolog/epilog sequences and unwind-aware helper calls on PowerPC.

## Risks
- Offsets must stay aligned with the ABI-defined save area layout.
- Because callers jump into the middle of a fallthrough chain, instruction ordering is part of the ABI.

## Test/build signals
- Build validation should inspect symbol emission and unwind CFI.
- Runtime coverage should come from functions that save and restore varying subsets of FPRs.

