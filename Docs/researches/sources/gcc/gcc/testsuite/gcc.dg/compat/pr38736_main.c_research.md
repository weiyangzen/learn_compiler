# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/pr38736_main.c

## Purpose
Drives a targeted regression test for PR38736 by comparing the alignment result computed in a normal TU against the same definition compiled with `-mavx`.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `aligned_x`, `aligned_y_avx`, then terminates through `exit` or a zero return. Test selection is further constrained by directives such as `dg-require-effective-target avx_runtime `.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `pr38736` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `pr38736_x.c`, `pr38736_y.c`.

## Risks
The test is target-sensitive, as shown by directives like `dg-require-effective-target avx_runtime `. Attribute-driven layout changes make the file sensitive to target ABI rules, warning defaults, and backend alignment decisions.

## Test/Build Signals
Build/test directives present in the source include `dg-require-effective-target avx_runtime `. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state. The driver-side success path is an explicit zero exit status or zero return from `main`.
