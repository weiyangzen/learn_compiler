# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-118.c

## Purpose
Checks that `__builtin_iseqsig` accepts `_BitInt` arguments alongside floating types in both argument orders.

## Important APIs/Data Structures
Functions `foo(float x, _BitInt(8) y)`, `bar(double x, unsigned _BitInt(162) y)`, and `baz(long double x, _BitInt(574) y)` each combine two builtin calls into a small integer result.

## Control Flow
Each function is a pure expression return that evaluates `__builtin_iseqsig(x, y)` and `__builtin_iseqsig(y, x)`.

## Dependencies
Requires `bitint575` and `-std=c23`.

## Integration Points
Exercises builtin typing and overload acceptance for floating/`_BitInt` pairs across several widths.

## Risks
If builtin argument validation only covers standard integers, `_BitInt` could be rejected or misconverted in one argument position.

## Test/Build Signals
Compile-only signal.
