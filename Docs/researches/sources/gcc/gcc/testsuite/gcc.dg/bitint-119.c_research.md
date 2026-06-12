# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-119.c

## Purpose
Regression test for aliasing a `_BitInt(63)` object as `_Complex char` and applying logical negation to the loaded value.

## Important APIs/Data Structures
Global `_BitInt(63) b` and `foo(void)` returning `!*(_Complex char *) &b`.

## Control Flow
Single expression return.

## Dependencies
Requires `-O2` and `_BitInt` support.

## Integration Points
Exercises alias analysis and truth-value conversion for an unusual reinterpret cast involving a wide integer object.

## Risks
Nonstandard aliasing patterns can trip optimization assumptions; this test keeps the behavior in minimal form.

## Test/Build Signals
Compile-only signal.
