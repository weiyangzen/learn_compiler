# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/nesting-1.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `for` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -Wno-deprecated-openmp". `dg-error` appears 55 time(s): dg-error "may not be closely nested"; dg-error "may not be closely nested"; dg-error "may not be closely nested"; plus 52 more.
- OpenMP or transform trigger syntax: `#pragma omp for`; `#pragma omp for /* { dg-error "may not be closely nested" } */`; `#pragma omp sections /* { dg-error "may not be closely nested" } */`; `#pragma omp section`; plus 123 more pragma sites.
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `f1` is a carrier for 10 `for` loop(s). The body carries `#pragma omp for`; `#pragma omp for /* { dg-error "may not be closely nested" } */`; `#pragma omp sections /* { dg-error "may not be closely nested" } */`.
2. `f2` is a carrier for 1 `for` loop(s). The body carries `#pragma omp ordered`; `#pragma omp for /* { dg-error "may not be closely nested" } */`; `#pragma omp sections /* { dg-error "may not be closely nested" } */`.
3. `f3` is a carrier for no explicit loop. The body carries `#pragma omp critical`; `#pragma omp ordered /* { dg-error "may not be closely nested" } */`; `#pragma omp scope /* { dg-error "may not be closely nested" } */`.
4. `f4` is a carrier for no explicit loop. The body carries `#pragma omp task`; `#pragma omp ordered /* { dg-error "may not be closely nested" } */`; `#pragma omp scope /* { dg-error "may not be closely nested" } */`.
5. `f5` is a carrier for 2 `for` loop(s). The body carries `#pragma omp for`; `#pragma omp ordered /* { dg-error "must be closely nested" } */`; `#pragma omp for ordered`.
6. `f6` is a carrier for no explicit loop. The body carries `#pragma omp critical (foo)`; `#pragma omp critical (bar)`; `#pragma omp critical`.
7. `f7` is a carrier for no explicit loop. The body carries `#pragma omp critical (foo2)`; `#pragma omp critical`; `#pragma omp critical (bar)`.
8. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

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
- Compiler flag signal: dg-options "-fopenmp -Wno-deprecated-openmp".
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
