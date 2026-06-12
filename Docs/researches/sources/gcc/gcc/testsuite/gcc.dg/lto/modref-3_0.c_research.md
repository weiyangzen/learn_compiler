# Research: sources/gcc/gcc/testsuite/gcc.dg/lto/modref-3_0.c

## Purpose
This LTO testcase uses `modref-3_0.c` as one translation unit in a link-time build. Its real subject is cross-translation-unit behavior under link-time optimization, including symbol resolution, type compatibility, or whole-program propagation.

## Important APIs/Data Structures
- top-level declaration `extern int *ptr;`

## Control Flow
- The executed path uses GCC builtins `__builtin_abort`, `__builtin_constant_p`, tying the behavior to GCC-specific lowering.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-lto-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- External functions `barrier`, `copy` must resolve from the runtime or companion translation units.
- External objects `ptr` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-lto-options { {-O2 -flto-partition=max -fdump-ipa-modref -fno-ipa-sra -fno-ipa-cp -flto} } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-require-effective-target linker_plugin }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-wpa-ipa-dump "parm 1 flags: no_direct_clobber no_direct_escape" "modref" } }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/lto/modref-3_0.c`, `sources/gcc/gcc/testsuite/gcc.dg/lto/modref-3_1.c`.
- Being under `gcc.dg/lto` means the file integrates with the linker plugin and GCC’s whole-program materialization pipeline rather than standing alone.
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- LTO cases are sensitive to cross-unit type layout, visibility, partitioning, and plugin behavior, so regressions may only appear in whole-program mode.

## Test/Build Signals
- Primary mode signal: `{ dg-lto-do run }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
