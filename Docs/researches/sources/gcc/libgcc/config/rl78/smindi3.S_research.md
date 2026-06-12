# Research: sources/gcc/libgcc/config/rl78/smindi3.S

## Purpose
Selects the signed minimum of two 64-bit integers on RL78.

## Important APIs/data structures
- Exports `___smindi3`.
- Uses the same return-register convention as the other RL78 `di3` helpers.

## Control flow
- Copies the first operand to the output registers.
- Performs most-significant-word-first comparison, correcting carry with both sign bits for signed ordering.
- If the second operand is smaller, it is copied over the initial result.

## Dependencies
- Includes `vregs.h`.

## Integration points
- Used for compiler-generated 64-bit signed `min` operations.

## Risks
- Like `smaxdi3`, correctness hinges on the signed compare trick in the highest word.

## Test/build signals
- Regression tests should mirror `smaxdi3` but assert minimum selection, especially for negative/positive crossings.

