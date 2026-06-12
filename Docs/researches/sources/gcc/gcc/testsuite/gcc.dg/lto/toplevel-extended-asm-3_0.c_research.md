# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/toplevel-extended-asm-3_0.c

## Purpose
This LTO testcase uses `toplevel-extended-asm-3_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `static int asm_var;`

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- Harness mode comes from `{ dg-lto-do link }`, which determines whether GCC only compiles, links, or runs the testcase.
- Harness directive `{ dg-lto-options {{-O2 -flto -flto-partition=1to1} } }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/toplevel-extended-asm-3_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/toplevel-extended-asm-3_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do link }`.
