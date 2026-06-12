# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/max_vf-1.c

## Purpose
This file validates OpenMP lowering for `parallel for simd schedule` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -O2 -fdump-tree-ompexp". `dg-additional-options` appears 1 time(s): dg-additional-options "-msse2 -mno-avx" { target { x86_64-*-* i?86-*-*. `dg-final` appears 3 time(s): dg-final { scan-tree-dump-times {\* 16; dg-final { scan-tree-dump-times {\+ 16; dg-final { scan-tree-dump-times {__builtin_GOMP_parallel_loop_nonmonotonic_dynamic \(.*, 16, 0\);.
- OpenMP or transform trigger syntax: `#pragma omp parallel for simd schedule (simd: static, 7)`; `#pragma omp parallel for simd schedule (simd : dynamic, 7)`.
- Defined functions: `f2`, `f3`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int a[N], b[N], c[N];`.
- Preprocessor surface: `N`.
- Lowering markers referenced in dump scans: `__builtin_GOMP_parallel_loop_nonmonotonic_dynamic`.

## Control Flow
1. `f2` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel for simd schedule (simd: static, 7)`.
2. `f3` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel for simd schedule (simd : dynamic, 7)`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Dump scans reference lowering symbols like `__builtin_GOMP_parallel_loop_nonmonotonic_dynamic`, tying the test to GCC's internal runtime interface and dump naming conventions.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- SIMD clauses make the file relevant to both OpenMP front-end handling and vectorizer-facing loop metadata generation.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp -O2 -fdump-tree-ompexp"; dg-additional-options "-msse2 -mno-avx" { target { x86_64-*-* i?86-*-*.
- Post-compilation validation uses 3 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
- Referenced lowering symbols include `__builtin_GOMP_parallel_loop_nonmonotonic_dynamic`, confirming that the test watches a specific compiler-to-runtime interface rather than only final codegen output.
