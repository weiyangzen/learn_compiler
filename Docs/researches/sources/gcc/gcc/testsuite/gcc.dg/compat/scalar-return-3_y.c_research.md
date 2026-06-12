# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-return-3_y.c

## Purpose
Builds the callee-side implementations that initialize globals and return `_Complex int`, `_Complex long`, `_Complex long long`, `_Complex double`, and `_Complex long double` when the target enables them directly or via variadic access paths.

## Important APIs/Data Structures
Key macros include `T`. The file mainly works through extern entry points such as `NAME`.

## Control Flow
The implementation side stores seeded values into globals, returns a selected global directly, echoes an incoming parameter, and when present scans a `va_list` until the final value becomes the function result.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently. Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
