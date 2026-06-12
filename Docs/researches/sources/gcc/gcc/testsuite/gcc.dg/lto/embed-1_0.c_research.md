# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/embed-1_0.c

## Purpose
This LTO testcase uses `embed-1_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `extern const unsigned char a[];`
- top-level declaration `extern const int asz;`

## Control Flow
- The executed path uses GCC builtins `__builtin_abort`, `__builtin_memcmp`, tying the behavior to GCC-specific lowering.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-lto-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- External objects `a`, `asz` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-lto-options { { -std=c23 -flto } } }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/embed-1_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/embed-1_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do run }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
