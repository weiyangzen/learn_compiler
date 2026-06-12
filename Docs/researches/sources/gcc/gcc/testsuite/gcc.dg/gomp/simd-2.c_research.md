# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/simd-2.c

## Purpose
This file validates OpenMP lowering for `for simd schedule` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-O2 -fopenmp -fdump-tree-vect-details". `dg-additional-options` appears 2 time(s): dg-additional-options "-msse2" { target { i?86-*-* x86_64-*-*; dg-additional-options "-mavx" { target avx. `dg-final` appears 1 time(s): dg-final { scan-tree-dump-times "vectorized \[1-9]\[0-9]* loops in function" 5 "vect" { target i?86-*-* x86_64-*-* aarch64-*-*.
- OpenMP or transform trigger syntax: `#pragma omp for simd schedule (simd: dynamic, 32) collapse(2)`; `#pragma omp parallel for simd schedule (simd: dynamic, 32) collapse(2)`; `#pragma omp distribute parallel for simd schedule (simd: dynamic, 32) collapse(2)`; `#pragma omp distribute simd dist_schedule (static, 128) collapse(2)`; plus 1 more pragma sites.
- Defined functions: `foo`, `bar`, `baz`, `qux`, `corge`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int a[10000][128];`.

## Control Flow
1. `foo` is a carrier for 2 `for` loop(s). The body carries `#pragma omp for simd schedule (simd: dynamic, 32) collapse(2)`.
2. `bar` is a carrier for 2 `for` loop(s). The body carries `#pragma omp parallel for simd schedule (simd: dynamic, 32) collapse(2)`.
3. `baz` is a carrier for 2 `for` loop(s). The body carries `#pragma omp distribute parallel for simd schedule (simd: dynamic, 32) collapse(2)`.
4. `qux` is a carrier for 2 `for` loop(s). The body carries `#pragma omp distribute simd dist_schedule (static, 128) collapse(2)`.
5. `corge` is a carrier for 2 `for` loop(s). The body carries `#pragma omp taskloop simd collapse(2)`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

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
- Compiler flag signal: dg-options "-O2 -fopenmp -fdump-tree-vect-details"; dg-additional-options "-msse2" { target { i?86-*-* x86_64-*-*; dg-additional-options "-mavx" { target avx.
- Post-compilation validation uses 1 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
