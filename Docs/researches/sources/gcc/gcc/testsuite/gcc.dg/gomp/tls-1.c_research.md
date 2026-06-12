# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/tls-1.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `threadprivate` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-require-effective-target` appears 1 time(s): dg-require-effective-target tls. `dg-error` appears 2 time(s): dg-error "undeclared"; dg-error "after first use".
- OpenMP or transform trigger syntax: `#pragma omp threadprivate (tp1, tp2, tp3, tp4, tp5)`; `#pragma omp threadprivate (undef) // { dg-error "undeclared" }`; `#pragma omp threadprivate (tp6) // { dg-error "after first use" }`.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int tp1;`; `static int tp2;`; `extern int tp3;`; `int tp4 = 1;`; `static int tp5 = 1;`; `int tp6;`.

## Control Flow
1. `foo` is a carrier for no explicit loop.
2. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Target gating is explicit: dg-require-effective-target tls.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
