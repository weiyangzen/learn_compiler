# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-127.c

## Purpose
Runtime regression for extremely wide unsigned arithmetic in a function that mixes division, multiplication, ternary comparison, modulo, and narrowing return conversion.

## Important APIs/Data Structures
Constant `_BitInt(12419) n`, global `unsigned g`, function `foo(unsigned a, unsigned b, unsigned c, unsigned _BitInt(256) z, unsigned _BitInt(12419) y)`, and `main` expecting `foo(0, 5, 5, 2, 0) == 2`.

## Control Flow
`foo` divides `y` by `b`, multiplies by `a`, subtracts a modulo result from global `g`, and returns `z` as `_BitInt(6)`. With the chosen inputs, the wide arithmetic collapses benignly and the narrow return should preserve value `2`.

## Dependencies
Requires `-O` and `__BITINT_MAXWIDTH__ >= 12419`.

## Integration Points
Exercises constant materialization, huge-width division/modulo, conditional selection on giant values, and narrowing return conversion.

## Risks
This file stresses width management far beyond native machine modes. Wrong-code can appear in arithmetic helpers, conditional expansion, or the final narrowing conversion.

## Test/Build Signals
Runtime signal via `__builtin_abort()` if the returned narrow value is wrong.
