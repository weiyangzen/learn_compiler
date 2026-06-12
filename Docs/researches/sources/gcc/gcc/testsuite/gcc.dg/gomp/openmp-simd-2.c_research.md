# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/openmp-simd-2.c

## Purpose
This file validates OpenMP lowering for `declare reduction` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp-simd -fdump-tree-original". `dg-final` appears 4 time(s): dg-final { scan-tree-dump-times "pragma omp simd reduction\\(u\\) reduction\\(t\\) reduction\\(\\+:s\\) aligned\\(a:32\\)" 1 "original"; dg-final { scan-tree-dump-times "pragma omp simd safelen\\(64\\)" 1 "original"; dg-final { scan-tree-dump-not "omp parallel" "original"; plus 1 more.
- OpenMP or transform trigger syntax: `#pragma omp declare reduction (+:struct S:omp_out.s += omp_in.s)`; `#pragma omp declare reduction (foo:struct S:omp_out.s += omp_in.s)`; `#pragma omp declare reduction (foo:int:omp_out += omp_in)`; `#pragma omp simd aligned(a : 32) reduction(+:s) reduction(foo:t, u)`; plus 1 more pragma sites.
- Defined functions: `foo`, `bar`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `extern void abort ();`; `int a[1024] __attribute__((aligned (32))) = { 1 };`; `struct S { int s; };`.

## Control Flow
1. `foo` is a carrier for 1 `for` loop(s). The body carries `#pragma omp simd aligned(a : 32) reduction(+:s) reduction(foo:t, u)`.
2. `bar` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel for simd num_threads(4) safelen(64)`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Extern declarations such as `abort` are harness hooks for side effects or abort-style validation, not deep subsystem dependencies.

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
- Compiler flag signal: dg-options "-fopenmp-simd -fdump-tree-original".
- Post-compilation validation uses 4 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
