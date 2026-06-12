# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-16.c

## Purpose
Ensures `__builtin_clear_padding` accepts `_BitInt` objects at several widths, including optional very wide modes.

## Important APIs/Data Structures
Global `_BitInt` objects `a` through `e` and `main`, which calls `__builtin_clear_padding` on each available object.

## Control Flow
`main` is a straight-line sequence of builtin calls guarded by `__BITINT_MAXWIDTH__` checks.

## Dependencies
Requires `-O2 -std=c23 -pedantic-errors` and `_BitInt` support.

## Integration Points
Exercises builtin acceptance for scalar `_BitInt` objects and whatever padding model GCC assigns to those modes.

## Risks
If the compiler misclassifies `_BitInt` as unsupported for `__builtin_clear_padding`, similar issues are likely for aggregates containing wide integers.

## Test/Build Signals
Compile-only signal. Acceptance is the main requirement; there is no runtime validation.
