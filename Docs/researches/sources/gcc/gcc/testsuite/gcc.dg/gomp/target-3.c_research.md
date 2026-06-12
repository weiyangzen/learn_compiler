# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/target-3.c

## Purpose
This file validates OpenMP lowering for `target map` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -fdump-tree-gimple". `dg-final` appears 1 time(s): dg-final { scan-tree-dump-times "map\\(struct:\\*s \\\[len: 2\\\]\\) map\\(alloc:s\[\\._0-9\]+->a \\\[len: \[0-9\]+\\\]\\) map\\(alloc:s\[\\._0-9\]+->b \\\[len: \[0-9\]+\\\]\\)" 2 "gimple".
- OpenMP or transform trigger syntax: `#pragma omp target map (alloc: s->a, s->b)`; `#pragma omp target enter data map (alloc: s->a, s->b)`.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int a, b;`; `};`.

## Control Flow
1. `foo` is a carrier for no explicit loop. The body carries `#pragma omp target map (alloc: s->a, s->b)`; `#pragma omp target enter data map (alloc: s->a, s->b)`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- Target-related pragmas connect the case to offloading validation, `declare target` bookkeeping, and mapping semantics even when the source never runs on a device.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp -fdump-tree-gimple".
- Post-compilation validation uses 1 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
