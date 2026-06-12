# Research: sources/gcc/libgcc/config/rl78/signbit.S

## Purpose
Implements `signbit`, `signbitf`, and `signbitl` for RL78 by directly reading the sign bit from the incoming floating-point representation.

## Important APIs/data structures
- Exports `_signbit`, `_signbitf`, and `_signbitl`.
- Returns the boolean result in `r8`/`r9`.

## Control flow
- `signbit` and `signbitf` examine byte `[sp+7]`; `signbitl` examines `[sp+11]`.
- Each entry initializes the result to zero, tests the sign bit, and overwrites the result with one if set.

## Dependencies
- Includes `vregs.h`.
- Assumes the target `float`, `double`, and `long double` argument layouts match the byte offsets used.

## Integration points
- Provides the runtime helper for C library/compiler expansions of `signbit` on RL78.

## Risks
- The implementation intentionally checks representation bits, not numeric ordering, so any ABI layout change would break it.

## Test/build signals
- Tests should include `+0`, `-0`, positive/negative finite values, and infinities for each supported floating type.

