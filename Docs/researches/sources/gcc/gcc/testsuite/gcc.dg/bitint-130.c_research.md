# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-130.c

## Purpose
Runtime test for C2Y integer-set semantics between `_BitInt(1)` and `_Float32`, `_Float64`, and `_Float32x`. It checks both direction conversions and the sign mapping for negative fractional inputs.

## Important APIs/Data Structures
`foo` stores three floating arguments into `_BitInt(1)` array elements, `bar` writes `_BitInt(1)` elements back into floating arrays, and `main` verifies fifteen conversions plus round-trip reads.

## Control Flow
`main` feeds positive fractions, negative fractions, zeros, and values below `-1` into slices of array `e`, then checks that the first nine results become `0` and the later ones become `-1`. It then seeds `e` with `0wb` and `~0wb` and verifies exact floating outputs from `bar`.

## Dependencies
Requires `-std=c2y -pedantic-errors -O2` plus float32, float64, and float32x effective targets.

## Integration Points
Exercises C2Y integer-set conversions at the smallest `_BitInt` width, array argument passing, and bidirectional conversions with standardized floating extended types.

## Risks
Integer-set rules are new and easy to misread, especially around negative fractional values mapping to `-1` for `_BitInt(1)`. This file makes that behavior explicit.

## Test/Build Signals
Runtime signal through `__builtin_abort()` on any conversion mismatch.
