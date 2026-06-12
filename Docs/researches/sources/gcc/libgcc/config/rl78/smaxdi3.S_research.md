# Research: sources/gcc/libgcc/config/rl78/smaxdi3.S

## Purpose
Selects the signed maximum of two 64-bit integers on RL78.

## Important APIs/data structures
- Exports `___smaxdi3`.
- Uses `r8`-`r15` as the return register block for the chosen operand.

## Control flow
- Copies the first operand into the return registers.
- Compares the second operand against the first from most-significant 16-bit word to least-significant word.
- The top-word compare adjusts carry with both sign bits to obtain signed ordering before optionally copying the second operand into the result.

## Dependencies
- Includes `vregs.h`.

## Integration points
- Satisfies GCC-generated calls for 64-bit signed `max` on RL78.

## Risks
- Signed ordering depends on the manual carry/sign correction in the top-word compare.
- The helper assumes the standard 64-bit stack argument layout used by RL78 libgcc callers.

## Test/build signals
- Useful tests cover equal values, differing high words, and mixed-sign operands near `INT64_MIN` and `INT64_MAX`.

