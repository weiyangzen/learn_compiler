# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-132.c

## Purpose
Runtime test for integer-set conversions between `_Float16` and `_BitInt(1)` under C2Y rules.

## Important APIs/Data Structures
`foo(_Float16 x)` returns `_BitInt(1)`, `bar(_BitInt(1) x)` returns `_Float16`, and `main` checks several positive and negative fractional inputs plus exact round trips for `0wb` and `~0wb`.

## Control Flow
`main` explicitly enumerates accepted mappings: values in `(-1, 1)` should convert to `0wb`, while values at or below `-1` should convert to `~0wb`; the reverse conversions must yield `0.f16` and `-1.f16`.

## Dependencies
Requires `-std=c2y -pedantic-errors -O2`, `float16`, and `float16_runtime`.

## Integration Points
Exercises the smallest floating format path for the same C2Y integer-set rules used in the wider conversion tests.

## Risks
Half-precision conversions are sometimes routed through distinct helpers, so they need their own dedicated coverage.

## Test/Build Signals
Runtime signal via `__builtin_abort()`.
