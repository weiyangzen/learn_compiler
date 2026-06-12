# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-6_y.c

## Purpose
Builds the callee-side implementations for receiving specialized scalar cases by value and validating every observed argument.

## Important APIs/Data Structures
The file is mostly declarative and contributes types, macros, or includes rather than standalone executable logic.

## Control Flow
The file provides initializers and callee-side validators. For variadic-enabled cases it walks `va_list` entries in order and checks each value against the expected offset sequence.

## Dependencies
Direct includes: `scalar-by-value-y.h`, `scalar-by-value-6.c`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
