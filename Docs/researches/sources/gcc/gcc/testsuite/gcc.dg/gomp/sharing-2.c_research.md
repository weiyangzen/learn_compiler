# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/sharing-2.c

## Purpose
This file is a positive OpenMP compile test for `parallel private`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-additional-options` appears 1 time(s): dg-additional-options "-Wno-deprecated-openmp".
- OpenMP or transform trigger syntax: `#pragma omp parallel private (i) shared (a)`; `#pragma omp parallel shared (a, i)`; `#pragma omp master`; `#pragma omp parallel private (i) shared (a)`; plus 1 more pragma sites.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `foo` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel private (i) shared (a)`; `#pragma omp parallel shared (a, i)`; `#pragma omp master`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-additional-options "-Wno-deprecated-openmp".
