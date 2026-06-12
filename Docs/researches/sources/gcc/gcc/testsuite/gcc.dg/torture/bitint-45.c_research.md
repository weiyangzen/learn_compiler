# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-45.c

## Purpose
- Tests `__builtin_sub_overflow_p` on `_BitInt` expressions whose mathematical result does not fit the destination type.
- Uses globals initialized from boundary-adjacent constants so the builtin sees already-formed wide operands.

## Important APIs/Data Structures
- Globals `a`, `b`, `c`, `d`
- `__builtin_sub_overflow_p(expr1, expr2, target-prototype)`
- `main` is a sequence of four boolean checks.

## Control Flow
- Global initializers create values just above `INT_MAX` or a large hex boundary.
- `main` calls `__builtin_sub_overflow_p` with different third operands to control the destination type and aborts if any overflow is not reported.

## Dependencies
- Width guards at 256 and 512 bits.
- GCC overflow-predicate builtin support.

## Integration Points
- Focused regression test for compile-time or folded overflow classification rather than runtime stored-result builtins.
- Especially relevant to middle-end range reasoning and constant folding.

## Risks
- The third argument controls the target type used for overflow classification, so type resolution bugs are likely.
- Wide constant initializers can be folded incorrectly before the builtin is evaluated.

## Test/Build Signals
- Runtime testsuite case with `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO configurations may be skipped.
