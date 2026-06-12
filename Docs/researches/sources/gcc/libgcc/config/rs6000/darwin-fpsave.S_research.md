# Research: sources/gcc/libgcc/config/rs6000/darwin-fpsave.S

## Purpose
Provides single-entry save and restore chains for Darwin floating-point callee-saved registers.

## Important APIs/data structures
- Exports private `saveFP` and `restFP`.
- Uses width-sensitive macros from `darwin-asm.h`.

## Control flow
- `saveFP` stores `f14`-`f31` plus the caller LR and returns.
- `restFP` restores `f14`-`f31`, reloads LR at the `f30` restore boundary, and returns to the caller.
- Callers may branch to interior offsets to save or restore only a suffix of registers.

## Dependencies
- Includes `darwin-asm.h`.

## Integration points
- Used by Darwin PowerPC code generation for out-of-line FPR spill/fill sequences.

## Risks
- The file explicitly warns that offsets inside the function body are part of the ABI contract.

## Test/build signals
- Validate by compiling functions that save different FPR subsets and ensuring correct returns and register preservation.

