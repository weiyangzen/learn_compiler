# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/target-2.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `target data map` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-error` appears 3 time(s): dg-error "invalid branch to/from OpenMP structured block"; dg-error "invalid entry to OpenMP structured block"; dg-error "invalid entry to OpenMP structured block". `dg-warning` appears 1 time(s): dg-warning "statement will never be executed".
- OpenMP or transform trigger syntax: `#pragma omp target data map(tofrom: y)`; `#pragma omp target data map(tofrom: y)`; `#pragma omp target data map(tofrom: y)`; `#pragma omp target data map(tofrom: y) // { dg-warning "statement will never be executed" }`.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `foo` is a carrier for 1 `for` loop(s). The body carries `#pragma omp target data map(tofrom: y)`; `#pragma omp target data map(tofrom: y)`; `#pragma omp target data map(tofrom: y)`.
2. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- Target-related pragmas connect the case to offloading validation, `declare target` bookkeeping, and mapping semantics even when the source never runs on a device.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
