# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/save-temps_0.c

## Purpose
This LTO testcase uses `save-temps_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- function `main(void)`

## Control Flow
- Primary flow centers on `main`, while the remaining declarations exist mainly to constrain optimization or diagnostics.

## Dependencies
- Harness mode comes from `{ dg-lto-do link }`, which determines whether GCC only compiles, links, or runs the testcase.
- Harness directive `{ dg-lto-options {{ -O -flto -save-temps}} }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/save-temps_0.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do link }`.
