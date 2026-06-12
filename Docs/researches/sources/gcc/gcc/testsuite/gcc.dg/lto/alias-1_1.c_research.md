# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/alias-1_1.c

## Purpose
This source is a focused GCC regression testcase around `alias-1_1.c`. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `extern float *ptr2;`

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- Compiler behavior is steered by `{ dg-options "-fno-strict-aliasing" }`, which enables the pass, dump stream, or target mode under test.
- External objects `ptr2` are supplied outside this file and shape linkage assumptions.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/alias-1_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/alias-1_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Build configuration signal: `{ dg-options "-fno-strict-aliasing" }`.
