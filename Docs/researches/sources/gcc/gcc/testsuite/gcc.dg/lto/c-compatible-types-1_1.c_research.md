# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/c-compatible-types-1_1.c

## Purpose
This source is a focused GCC regression testcase around `c-compatible-types-1_1.c`. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `enum a {test1, test2, test3=INT_MAX};`
- top-level declaration `enum a a;`
- top-level declaration `enum a *b;`
- header dependency `limits.h`

## Control Flow
- The executed path uses GCC builtins `__builtin_abort`, tying the behavior to GCC-specific lowering.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- `limits.h` provides required declarations or macros used by this translation unit.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/c-compatible-types-1_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/c-compatible-types-1_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.
- Shared headers are part of the contract, so type and declaration consistency across units is central to the scenario.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
