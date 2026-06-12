# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-3_y.c

## Purpose
Builds the callee-side implementations for receiving `_Complex int`, `_Complex long`, `_Complex long long`, `_Complex double`, and `_Complex long double` when the target enables them by value and validating every observed argument.

## Important APIs/Data Structures
Key macros include `T`. The file mainly works through extern entry points such as `NAME`.

## Control Flow
The file provides initializers and callee-side validators. For variadic-enabled cases it walks `va_list` entries in order and checks each value against the expected offset sequence.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently. Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
