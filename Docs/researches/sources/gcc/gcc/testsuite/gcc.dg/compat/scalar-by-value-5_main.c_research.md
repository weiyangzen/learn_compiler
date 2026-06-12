# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-5_main.c

## Purpose
Drives a scalar argument-passing compatibility test for specialized scalar cases.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `longlong_i_doit`, `longlong_d_doit`, `complexint_i_doit`, `complexint_d_doit`, `complexdouble_i_doit`, `complexdouble_d_doit`, `complexlonglong_i_doit`, `complexlonglong_d_doit`, then terminates through `exit` or a zero return. Test selection is further constrained by directives such as `dg-options "-O" `.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `scalar-by-value` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `scalar-by-value-1_main.c`, `scalar-by-value-1_x.c`, `scalar-by-value-1_y.c`, `scalar-by-value-2_main.c`.

## Risks
The test is target-sensitive, as shown by directives like `dg-options "-O" `.

## Test/Build Signals
Build/test directives present in the source include `dg-options "-O" `. The driver-side success path is an explicit zero exit status or zero return from `main`.
