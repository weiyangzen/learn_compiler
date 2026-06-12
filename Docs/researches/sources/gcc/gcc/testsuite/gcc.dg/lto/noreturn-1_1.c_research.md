# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/noreturn-1_1.c

## Purpose
This source is a focused GCC regression testcase around `noreturn-1_1.c`. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- The testcase depends primarily on the GCC DejaGnu harness directives embedded in comments.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/noreturn-1_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/noreturn-1_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- The strongest signal is whether the GCC testsuite harness accepts and processes the file under the declared scenario.
