# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-return-3_main.c

## Purpose
Drives a scalar return-value compatibility test for `_Complex int`, `_Complex long`, `_Complex long long`, `_Complex double`, and `_Complex long double` when the target enables them.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `scalar_return_3_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `scalar-return` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `scalar-return-1_main.c`, `scalar-return-1_x.c`, `scalar-return-1_y.c`, `scalar-return-2_main.c`.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
