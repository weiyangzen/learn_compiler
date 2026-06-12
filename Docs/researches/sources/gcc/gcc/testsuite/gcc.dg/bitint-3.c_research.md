# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-3.c

## Purpose
Checks that signed and unsigned `_BitInt` globals and struct fields can be initialized from `wb` literals at several widths, including optional 128-bit and 575-bit cases.

## Important APIs/Data Structures
Global variables `a` through `j`, `struct S` with `_BitInt(2)` and `_BitInt(6)` fields, and helper functions `foo` and `bar` that perform plain assignment and compound assignment.

## Control Flow
`foo` copies initialized globals and struct members into peers. `bar` repeats the same coverage through `+=` so the compiler must lower both plain stores and read-modify-write forms.

## Dependencies
Depends on `-std=c23 -pedantic-errors` and the `bitint` effective target; wider sections are gated by `__BITINT_MAXWIDTH__`.

## Integration Points
Exercises literal lowering, global initialization, struct field access, and compound assignment code generation for small and very wide `_BitInt` types.

## Risks
Problems in constant materialization or sign extension would show up here before more complicated optimizer tests, especially in the optional 128-bit and 575-bit paths.

## Test/Build Signals
Compile-only signal. The file succeeds if all declarations and assignments are accepted and lowered cleanly.
