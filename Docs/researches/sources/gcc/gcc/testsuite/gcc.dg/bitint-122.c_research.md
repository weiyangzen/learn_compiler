# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-122.c

## Purpose
Runtime regression for a shift expression whose count depends on division and modulo involving `_BitInt(129)`.

## Important APIs/Data Structures
Function `foo(int a, _BitInt(129) b, char c)` returns `c << (5 / b % (0xdb75dbf5 | a))`. `main` calls `foo(0, 6, 1)` and expects `1`.

## Control Flow
With the test input, `5 / 6` truncates to zero and the shift count becomes zero, so the return value should be unchanged. `main` aborts otherwise.

## Dependencies
Requires `-Og -ftree-vrp -fno-tree-dce` and `__BITINT_MAXWIDTH__ >= 129`.

## Integration Points
Exercises value-range propagation and simplification of wide integer divisions that feed shift counts.

## Risks
Incorrect VRP or DCE interaction could miscompute the zero shift count or treat the expression as undefined.

## Test/Build Signals
Runtime signal via `__builtin_abort()`.
