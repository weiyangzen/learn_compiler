# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-63.c

## Purpose
This PR `libgcc/114327` file validates simple signed division and modulo edge cases for `_BitInt(256)`. It specifically checks that `% 1` returns zero and `1 / negative_large` truncates toward zero.

## Important APIs/Data Structures
Two helpers are defined: `foo(_BitInt(256) b, _BitInt(256) c)` returning `b % c`, and `bar(_BitInt(256) b, _BitInt(256) c)` returning `b / c`. No globals or structs are involved.

## Control Flow
`main` runs only when `__BITINT_MAXWIDTH__ >= 256`. It aborts if `foo(-0x9e9b9fe60wb, 1wb)` is nonzero or if `bar(1wb, -0x9e9b9fe60wb)` is nonzero.

## Dependencies
The source depends on signed wide division/modulo semantics and likely libgcc helper support on some targets. It is built with `-std=c23`.

## Integration Points
This regression covers the simplest possible signed helper results, making it a good canary for quotient rounding and remainder-sign conventions in the wide arithmetic runtime path.

## Risks
If the helper uses the wrong rounding convention or mishandles one as a divisor, these trivial cases fail despite looking simple.

## Test/Build Signals
Success signal: both helper calls return zero. Build signal: the regression is inactive on targets below 256-bit support.
