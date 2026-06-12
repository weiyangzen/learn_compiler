# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-2_y.c

## Purpose
Builds the callee-side implementations for receiving smaller integral types and `float` by value and validating every observed argument.

## Important APIs/Data Structures
Key macros include `T`. The file mainly works through extern entry points such as `NAME`.

## Control Flow
The file provides initializers and callee-side validators. For variadic-enabled cases it walks `va_list` entries in order and checks each value against the expected offset sequence.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
