# Research: sources/gcc/libgcc/config/rl78/lshrsi3.S

## Purpose
Implements logical right shift of a 32-bit integer for RL78 in assembly.

## Important APIs/data structures
- Exports `___lshrsi3`.
- Uses `r8`-`r11` as the 32-bit result register tuple and `b` as the shift counter.

## Control flow
- Counts `>= 32` return zero immediately.
- Count `0` copies the input directly to the output registers.
- Counts `>= 16` zero the high half, move the original high half down, then continue shifting the remaining low 4-bit count.
- Smaller counts perform one explicit shift setup and then iterate until the counter reaches zero.

## Dependencies
- Includes `vregs.h` for RL78 function macros and virtual register aliases.

## Integration points
- Serves as the libgcc backend for compiler-generated logical right shifts on 32-bit values.

## Risks
- The split handling for `>= 16` counts is ABI-sensitive and assumes the input stack layout shown in comments.
- Any mismatch in caller expectations for result register ordering would corrupt values silently.

## Test/build signals
- Assembly should be linked into RL78 libgcc only.
- Regression tests should cover every count bucket: `0`, `1`, `15`, `16`, `17`, `31`, and `32`.

