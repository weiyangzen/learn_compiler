# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/simd-clones-2.c

## Purpose
This file validates OpenMP lowering for `declare simd inbranch uniform` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-options` appears 1 time(s): dg-options "-fopenmp -fdump-tree-optimized -O". `dg-final` appears 19 time(s): dg-final { scan-tree-dump {(?n)^__attribute__\(\(omp declare simd \(notinbranch aligned\(2:32\)\), omp declare simd \(inbranch uniform\(2\) linear\(1:66\)\)\)\)$; dg-final { scan-tree-dump {(?n)^__attribute__\(\(omp declare simd \(notinbranch uniform\(0\) aligned\(0:32\) linear\(2:1\)\)\)\)$; dg-final { scan-tree-dump "_ZGVnN2ua32vl_setArray" "optimized" { target aarch64*-*-*; plus 16 more.
- OpenMP or transform trigger syntax: `#pragma omp declare simd inbranch uniform(c) linear(b:66)`; `#pragma omp declare simd notinbranch aligned(c:32)`; `#pragma omp declare simd uniform(a) aligned(a:32) linear(k:1) notinbranch`.
- Defined functions: `addit`, `setArray`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `addit` is a carrier for no explicit loop.
2. `setArray` is a carrier for no explicit loop.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- SIMD clauses make the file relevant to both OpenMP front-end handling and vectorizer-facing loop metadata generation.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Compiler flag signal: dg-options "-fopenmp -fdump-tree-optimized -O".
- Post-compilation validation uses 19 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
