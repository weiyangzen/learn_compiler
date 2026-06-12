# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-131.c

## Purpose
Companion to `bitint-130.c` for `_Float128` and `_Float64x`, keeping the same `_BitInt(1)` integer-set conversion semantics on wider floating formats.

## Important APIs/Data Structures
Functions `foo` and `bar` move values between `_BitInt(1)` arrays and `_Float128`/`_Float64x` arrays; `main` checks ten input conversions and a two-element round trip.

## Control Flow
The runtime structure mirrors `bitint-130.c`: populate slices of `_BitInt(1)` output from several floating literals, verify the sign pattern, then convert `0wb` and `~0wb` back to floating results.

## Dependencies
Requires `-std=c2y -pedantic-errors -O2`, `float128`, and `float64x` effective targets.

## Integration Points
Exercises the same C2Y integer-set semantics on different floating formats and ABI paths.

## Risks
Wider FP formats often have separate conversion helpers. This test ensures the new integer-set rules are implemented consistently across them.

## Test/Build Signals
Runtime signal.
