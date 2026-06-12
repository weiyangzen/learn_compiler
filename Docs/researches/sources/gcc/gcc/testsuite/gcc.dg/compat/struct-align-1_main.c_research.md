# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-align-1_main.c

## Purpose
Drives a structure layout and alignment compatibility test across paired translation units.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `struct_align_1_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `struct-align` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `struct-align-1.h`, `struct-align-1_x.c`, `struct-align-1_y.c`, `struct-align-2.h`.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
