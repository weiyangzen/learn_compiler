# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/sink-fold-1.c

## Purpose
This file validates OpenMP lowering for `parallel for ordered` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -fdump-tree-omplower". `dg-additional-options` appears 1 time(s): dg-additional-options "-Wno-deprecated-openmp". `dg-final` appears 1 time(s): dg-final { scan-tree-dump-times "omp ordered depend\\(sink:i-2,j-2,k\\+2\\)" 1 "omplower" { xfail *-*-*.
- OpenMP or transform trigger syntax: `#pragma omp parallel for ordered(3)`; `#pragma omp ordered \`; `#pragma omp ordered depend(source)`.
- Defined functions: `funk`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int i,j,k, N;`; `extern void bar();`.

## Control Flow
1. `funk` is a carrier for 3 `for` loop(s). The body carries `#pragma omp parallel for ordered(3)`; `#pragma omp ordered \`; `#pragma omp ordered depend(source)`. It calls `the`; `depend`; `bar`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Extern declarations such as `bar` are harness hooks for side effects or abort-style validation, not deep subsystem dependencies.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp -fdump-tree-omplower"; dg-additional-options "-Wno-deprecated-openmp".
- Post-compilation validation uses 1 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
