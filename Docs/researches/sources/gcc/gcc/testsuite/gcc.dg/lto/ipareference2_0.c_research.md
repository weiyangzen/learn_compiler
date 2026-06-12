# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/ipareference2_0.c

## Purpose
This LTO testcase uses `ipareference2_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `int b,c,d,e,f;`
- top-level declaration `int *a[5]={&b,&c,&c,&e};`

## Control Flow
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-lto-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Harness directive `{ dg-lto-options {{ -O1 -flto -flto-partition=1to1 -fwhole-program}} }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/ipareference2_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/ipareference2_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do run }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
