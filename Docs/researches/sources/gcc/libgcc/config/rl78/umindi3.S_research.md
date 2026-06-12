# Research: sources/gcc/libgcc/config/rl78/umindi3.S

## Purpose
Selects the unsigned minimum of two 64-bit integers on RL78.

## Important APIs/data structures
- Exports `___umindi3`.
- Uses the standard RL78 64-bit return register block.

## Control flow
- Starts with operand one as the provisional result.
- Performs most-significant-word-first unsigned comparisons.
- Copies operand two into the result only when it is strictly smaller.

## Dependencies
- Includes `vregs.h`.

## Integration points
- Implements compiler-emitted unsigned 64-bit `min` operations.

## Risks
- Behavior is straightforward, with the main risk being stack-layout or register-convention mismatch.

## Test/build signals
- Tests should mirror `umaxdi3` but assert minimum selection across high-word and low-word differences.

