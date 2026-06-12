# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-1_main.c

## Purpose
Drives a scalar argument-passing compatibility test for integer, long integer, and binary floating-point scalars that also participate in `va_arg`.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `scalar_by_value_1_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `scalar-by-value` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `scalar-by-value-1_x.c`, `scalar-by-value-1_y.c`, `scalar-by-value-2_main.c`, `scalar-by-value-2_x.c`.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
