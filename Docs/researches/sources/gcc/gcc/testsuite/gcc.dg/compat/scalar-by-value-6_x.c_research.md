# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-6_x.c

## Purpose
Builds the caller-side and local checker layer for passing specialized scalar cases by value through fixed-parameter and, when enabled, variadic functions.

## Important APIs/Data Structures
The file is mostly declarative and contributes types, macros, or includes rather than standalone executable logic.

## Control Flow
The file allocates a bank of globals, initializes them with predictable offsets, runs straight-through fixed-parameter tests, optionally runs variadic tests when `test_va` is enabled, and usually runs a second interleaved call pattern to force arguments into different positions.

## Dependencies
Direct includes: `scalar-by-value-x.h`, `scalar-by-value-6.c`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
