# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-2_1.c

## Purpose
This source is a focused GCC regression testcase around `fnptr-from-rec-2_1.c`. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `extern struct fnptrs fp;`
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- External objects `fp` are supplied outside this file and shape linkage assumptions.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-2_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-2_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- The strongest signal is whether the GCC testsuite harness accepts and processes the file under the declared scenario.
