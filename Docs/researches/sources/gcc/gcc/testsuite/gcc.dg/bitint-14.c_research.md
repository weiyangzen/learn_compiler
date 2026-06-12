# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-14.c

## Purpose
Negative compile test for enum interactions with `_BitInt` in strict C23 mode, including invalid underlying types and oversized enumerator values.

## Important APIs/Data Structures
Defines enums `A` and `B` with `_BitInt` underlying types that must be rejected, plus enums `C` and `D` with `wb` and `uwb` enumerators that stress representability limits.

## Control Flow
Pure declaration file. The expected behavior is a set of compile-time diagnostics on the enum definitions.

## Dependencies
Requires `bitint575` and `-std=c23 -pedantic-errors`.

## Integration Points
Exercises enum parsing, validation of underlying-type syntax, range checking of enumerator constants, and interaction with `intmax_t` or the largest supported integer range.

## Risks
If GCC accidentally accepts `_BitInt` as an enum base or silently wraps giant enumerators, later enum lowering would be operating outside the intended language rules.

## Test/Build Signals
Compile-only negative signal through the expected `dg-error` diagnostics.
