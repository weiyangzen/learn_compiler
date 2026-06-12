# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/linear-1.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `for linear` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp". `dg-additional-options` appears 1 time(s): dg-additional-options "-Wno-deprecated-openmp". `dg-error` appears 8 time(s): dg-error "iteration variable .i. should not be linear"; dg-error ".linear. is not valid for .#pragma omp distribute parallel for."; dg-error "iteration variable .i. should not be linear"; plus 5 more.
- OpenMP or transform trigger syntax: `#pragma omp for linear (i:1) /* { dg-error "iteration variable .i. should not be linear" } */`; `#pragma omp distribute parallel for linear (i:1) /* { dg-error ".linear. is not valid for .#pragma omp distribute parallel for." } */`; `#pragma omp parallel for linear (i:1) collapse(1) /* { dg-error "iteration variable .i. should not be linear" } */`; `#pragma omp for linear (i:1) linear (j:2) collapse(2) /* { dg-error "iteration variable .i. should not be linear" } */`; plus 3 more pragma sites.
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int i, j;`.

## Control Flow
1. `f1` is a carrier for 1 `for` loop(s). The body carries `#pragma omp for linear (i:1) /* { dg-error "iteration variable .i. should not be linear" } */`.
2. `f2` is a carrier for 1 `for` loop(s). The body carries `#pragma omp distribute parallel for linear (i:1) /* { dg-error ".linear. is not valid for .#pragma omp distribute parallel for." } */`.
3. `f3` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel for linear (i:1) collapse(1) /* { dg-error "iteration variable .i. should not be linear" } */`.
4. `f4` is a carrier for 2 `for` loop(s). The body carries `#pragma omp for linear (i:1) linear (j:2) collapse(2) /* { dg-error "iteration variable .i. should not be linear" } */`.
5. `f5` is a carrier for 2 `for` loop(s). The body carries `#pragma omp target teams distribute parallel for linear (i:1) linear (j:2) collapse(2) /* { dg-error ".linear. is not valid for .#pragma omp target teams distribute parallel for." } */`.
6. `f6` is a carrier for 2 `for` loop(s). The body carries `#pragma omp parallel for linear (i:1) collapse(2) linear (j:2) /* { dg-error "iteration variable .i. should not be linear" } */`.
7. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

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
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp"; dg-additional-options "-Wno-deprecated-openmp".
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
