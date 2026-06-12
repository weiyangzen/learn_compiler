# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/master-1.c

## Purpose
This file is a positive OpenMP compile test for `master`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-additional-options` appears 1 time(s): dg-additional-options "-Wno-deprecated-openmp".
- OpenMP or transform trigger syntax: `#pragma omp master`; `#pragma omp master`; `#pragma omp master`; `#pragma omp master`; plus 1 more pragma sites.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `extern void bar(int);`.

## Control Flow
1. `foo` is a carrier for no explicit loop. The body carries `#pragma omp master`; `#pragma omp master`; `#pragma omp master`. It calls `bar`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Extern declarations such as `bar` are harness hooks for side effects or abort-style validation, not deep subsystem dependencies.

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
- Compiler flag signal: dg-additional-options "-Wno-deprecated-openmp".
