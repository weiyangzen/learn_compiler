# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-dfp_main.c

## Purpose
Drives a scalar argument-passing compatibility test for decimal floating-point scalars.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `scalar_by_value_dfp_x`, then terminates through `exit` or a zero return. Test selection is further constrained by directives such as `dg-require-compat-dfp "" `.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `scalar-by-value` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `scalar-by-value-1_main.c`, `scalar-by-value-1_x.c`, `scalar-by-value-1_y.c`, `scalar-by-value-2_main.c`.

## Risks
The test is target-sensitive, as shown by directives like `dg-require-compat-dfp "" `. Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
Build/test directives present in the source include `dg-require-compat-dfp "" `. The driver-side success path is an explicit zero exit status or zero return from `main`.
