# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-25.c

## Purpose
Checks that `_BitInt` extensions still compile in C11 even with `-pedantic-errors` once the explicit C11-to-C23 compatibility warning class is disabled.

## Important APIs/Data Structures
Uses the same declarations as `bitint-24.c` and relies on `__extension__` for selected forms.

## Control Flow
Declaration-only acceptance test with no runtime path.

## Dependencies
Requires `-std=c11 -Wno-c11-c23-compat -pedantic-errors`.

## Integration Points
Exercises the interaction between pedantic mode, warning-class suppression, and GCC extension acceptance for `_BitInt` constructs.

## Risks
Pedantic handling changes could unintentionally break extension code that this test currently treats as supported.

## Test/Build Signals
Compile-only positive signal with no expected diagnostics.
