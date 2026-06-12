# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-return-3_x.c

## Purpose
Builds the caller-side harness that initializes globals, invokes return-producing functions, and checks returned `_Complex int`, `_Complex long`, `_Complex long long`, `_Complex double`, and `_Complex long double` when the target enables them.

## Important APIs/Data Structures
Key macros include `T`. Direct function bodies in this file include `scalar_return_3_x`.

## Control Flow
The harness initializes globals, verifies stored values, then checks return paths that use zero arguments, one by-value argument, and sometimes several variadic arguments. Failures are routed through the shared debug macros and the global `fails` counter.

## Dependencies
Direct includes: `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state. Several harnesses also gate success on the shared `fails` counter reaching zero at the end of the top-level test function.
