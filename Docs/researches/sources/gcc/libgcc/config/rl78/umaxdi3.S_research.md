# Research: sources/gcc/libgcc/config/rl78/umaxdi3.S

## Purpose
Selects the unsigned maximum of two 64-bit integers on RL78.

## Important APIs/data structures
- Exports `___umaxdi3`.
- Returns the chosen operand in `r8`-`r15`.

## Control flow
- Initializes the result with the first operand.
- Compares unsigned 16-bit words from most to least significant.
- Replaces the result with the second operand only when it is strictly larger.

## Dependencies
- Includes `vregs.h`.

## Integration points
- Used by compiler-generated unsigned 64-bit `max` operations.

## Risks
- The routine is simple, but it assumes the caller stack layout and endian ordering used by the other RL78 `di3` helpers.

## Test/build signals
- Tests should cover equality, differing top words, and values that differ only in low words.

