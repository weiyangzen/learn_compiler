# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-70.c

## Purpose
This PR `libgcc/114762` regression checks that dividing `1` by the 65-bit signed value `-2^64` in a 255-bit signed result type truncates to zero. It is a minimal signed wide-division correctness test.

## Important APIs/Data Structures
`foo(signed _BitInt(255) a, signed _BitInt(65) b)` returns `a / b`. The function is marked `__noipa__` to preserve the call boundary.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 255`, `main` calls `foo(1, -0xffffffffffffffffwb - 1wb)` and aborts unless the result is zero.

## Dependencies
The source depends on signed wide division lowering and correct truncation toward zero. It is built with `-std=c23`.

## Integration Points
This guards the libgcc/helper or backend path for a very small numerator divided by a large negative denominator of a different width.

## Risks
If the compiler mishandles sign extension of the divisor or chooses the wrong rounding mode, the result could become `-1` or another nonzero value.

## Test/Build Signals
Success signal: the helper returns `0`. Build signal: the file only activates on targets with 255-bit `_BitInt`.
