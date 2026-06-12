# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-3_main.c

## Purpose
Drives a scalar argument-passing compatibility test for `_Complex int`, `_Complex long`, `_Complex long long`, `_Complex double`, and `_Complex long double` when the target enables them.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `scalar_by_value_3_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `scalar-by-value` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `scalar-by-value-1_main.c`, `scalar-by-value-1_x.c`, `scalar-by-value-1_y.c`, `scalar-by-value-2_main.c`.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
