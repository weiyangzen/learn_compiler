# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-complex-2_main.c

## Purpose
Runs an x86_64-only regression test for by-value passing of structs that contain complex data, returning success immediately on other targets.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `struct_complex_2_x`, then terminates through `exit` or a zero return. Test selection is further constrained by directives such as `dg-options "-O" `.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `struct-complex` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `struct-complex-1.h`, `struct-complex-1_main.c`, `struct-complex-1_x.c`, `struct-complex-1_y.c`. The logical comparison is between native complex members and equivalent scalarized representations, which makes the file useful as an integration point between front-end type lowering and backend calling convention code.

## Risks
The test is target-sensitive, as shown by directives like `dg-options "-O" `.

## Test/Build Signals
Build/test directives present in the source include `dg-options "-O" `. The driver-side success path is an explicit zero exit status or zero return from `main`.
