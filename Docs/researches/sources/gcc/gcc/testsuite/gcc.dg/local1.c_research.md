# Research: sources/gcc/gcc/testsuite/gcc.dg/local1.c

## Purpose
This source is a focused GCC regression testcase around `local1.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- top-level declaration `static int i;`
- top-level declaration `extern int i;`

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- External objects `i` are supplied outside this file and shape linkage assumptions.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- The strongest signal is whether the GCC testsuite harness accepts and processes the file under the declared scenario.
