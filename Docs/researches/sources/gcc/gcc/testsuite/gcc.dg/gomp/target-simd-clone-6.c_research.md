# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/target-simd-clone-6.c

## Purpose
This file validates OpenMP lowering for `declare target` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-options` appears 1 time(s): dg-options "-fopenmp -O2". `dg-additional-options` appears 2 time(s): dg-additional-options "-fopenmp-target-simd-clone=any -fdump-ipa-simdclone-details"; dg-additional-options "-Wno-deprecated-openmp". `dg-final` appears 2 time(s): dg-final { scan-ipa-dump "body contains unsafe function call" "simdclone" { target x86_64-*-*; dg-final { scan-ipa-dump-not "Generated .* clone" "simdclone" { target x86_64-*-*.
- OpenMP or transform trigger syntax: `#pragma omp declare target`; `#pragma omp end declare target`; `#pragma omp for simd`.
- Defined functions: `addit`, `callit`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `extern int f (int);`.

## Control Flow
1. `addit` is a carrier for no explicit loop. It calls `f`.
2. `callit` is a carrier for 1 `for` loop(s). The body carries `#pragma omp for simd`. It calls `addit`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Extern declarations such as `f` are harness hooks for side effects or abort-style validation, not deep subsystem dependencies.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- Target-related pragmas connect the case to offloading validation, `declare target` bookkeeping, and mapping semantics even when the source never runs on a device.
- SIMD clauses make the file relevant to both OpenMP front-end handling and vectorizer-facing loop metadata generation.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Compiler flag signal: dg-options "-fopenmp -O2"; dg-additional-options "-fopenmp-target-simd-clone=any -fdump-ipa-simdclone-details"; dg-additional-options "-Wno-deprecated-openmp".
- Post-compilation validation uses 2 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
