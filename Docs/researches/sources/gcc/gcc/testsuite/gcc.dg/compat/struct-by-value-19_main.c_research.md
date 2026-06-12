# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-19_main.c

## Purpose
Drives a by-value struct compatibility test for heterogeneous aggregate types imported from `mixed-struct-*`, including double-heavy and float/int-interleaved layouts.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `struct_by_value_19_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `struct-by-value` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `struct-by-value-10_main.c`, `struct-by-value-10_x.c`, `struct-by-value-10_y.c`, `struct-by-value-11_main.c`.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
