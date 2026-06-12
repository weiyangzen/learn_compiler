# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/scan-1.c

## Purpose
This file is a positive OpenMP compile test for `parallel for reduction`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: No `dg-*` directives are embedded in the file body, so behavior is driven mainly by the file name, default testsuite rules, and any compiler flags passed by the surrounding harness.
- OpenMP or transform trigger syntax: `#pragma omp parallel for reduction(inscan, +:r)`; `#pragma omp scan inclusive(r)`; `#pragma omp parallel for reduction(inscan, +:r)`; `#pragma omp scan exclusive(r)`; plus 4 more pragma sites.
- Defined functions: `foo`, `bar`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int baz (void);`; `void qux (int);`; `int r;`; `bar ();`; `return r;`.

## Control Flow
1. `foo` is a carrier for 2 `for` loop(s). The body carries `#pragma omp parallel for reduction(inscan, +:r)`; `#pragma omp scan inclusive(r)`; `#pragma omp parallel for reduction(inscan, +:r)`. It calls `bar`; `baz`; `qux`.
2. `bar` is a carrier for 2 `for` loop(s). The body carries `#pragma omp parallel for reduction(inscan, +:r)`; `#pragma omp scan inclusive(r)`; `#pragma omp parallel for reduction(inscan, +:r)`. It calls `baz`; `qux`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
