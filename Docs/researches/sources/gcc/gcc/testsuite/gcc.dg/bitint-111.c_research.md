# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-111.c

## Purpose
Another division-by-zero warning regression, this time inside an infinite loop with a cast to `unsigned _BitInt(512)` and a floating comparison side effect.

## Important APIs/Data Structures
Global `float f`, global `_BitInt(255) b`, and `foo(signed char c)` with `c %= (unsigned _BitInt(512)) 0;` followed by `f /= b >= c;`.

## Control Flow
Infinite `for (;;)` loop repeatedly executes the zero-divisor modulo and then a floating division by the comparison result.

## Dependencies
Requires `bitint575` and `-O2`.

## Integration Points
Exercises diagnosis of zero divisors after wide casts and the optimizer's handling of mixed integer/float expressions in an infinite loop.

## Risks
Looping structure and casted zero constants can sometimes suppress front-end or VRP warnings. This test keeps that path explicit.

## Test/Build Signals
Compile-only signal with one expected `division by zero` warning.
