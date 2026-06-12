# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-1_0.c

## Purpose
This LTO testcase uses `fnptr-from-rec-1_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `struct fnptrs fp;`
- top-level declaration `volatile int v;`
- GCC attribute usage `__attribute__((noinline))`
- GCC attribute usage `__attribute__((noipa))`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.

## Dependencies
- Harness mode comes from `{ dg-lto-do link }`, which determines whether GCC only compiles, links, or runs the testcase.
- Harness directive `{ dg-lto-options { { -O3 -flto -fdump-ipa-devirt } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-wpa-ipa-dump "num speculative call targets: 1" "devirt" } }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-1_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/fnptr-from-rec-1_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.

## Risks
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do link }`.
