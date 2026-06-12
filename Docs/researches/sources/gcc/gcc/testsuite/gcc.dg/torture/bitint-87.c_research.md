# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-87.c

## Purpose
This PR `middle-end/123635` variant extends the `bitintext.h` coverage to multiplication, division, and floating-point-to-`_BitInt` conversions. It checks both arithmetic results and how those results are materialized in memory.

## Important APIs/Data Structures
Globals `a` through `h` and `i` through `n` are all 513-bit signed or unsigned values. `f1` computes signed and unsigned `*` and `/` results and validates them with `BEXTC`; `f2` converts `float`, `double`, and `long double` values into signed and unsigned `_BitInt(513)` globals and validates those conversions.

## Control Flow
`main` poisons the global storage with alternating byte patterns, runs `f1` on one fixed input tuple, re-poisons the conversion-result globals, and then runs `f2` on one set of floating constants.

## Dependencies
The source depends on `bitintext.h`, wide multiplication/division lowering, and floating-to-integer conversion rules for `_BitInt`.

## Integration Points
This test joins arithmetic helper expansion and floating conversion code paths with the shared extraction harness, providing coverage well beyond plain integer addition/subtraction.

## Risks
Potential issues include bad wide divide/multiply helpers, partial stores that leave poison bytes behind, and wrong rounding or sign behavior when converting from floating-point values.

## Test/Build Signals
Success signal: every `BEXTC` invocation inside the helpers passes. Build signal: the file requires `__BITINT_MAXWIDTH__ >= 513`.
