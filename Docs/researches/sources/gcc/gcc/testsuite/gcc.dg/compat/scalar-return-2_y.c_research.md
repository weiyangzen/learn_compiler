# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-return-2_y.c

## Purpose
Builds the callee-side implementations that initialize globals and return smaller integral types and `float` directly or via variadic access paths.

## Important APIs/Data Structures
Key macros include `T`. The file mainly works through extern entry points such as `NAME`.

## Control Flow
The implementation side stores seeded values into globals, returns a selected global directly, echoes an incoming parameter, and when present scans a `va_list` until the final value becomes the function result.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
