# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/static.c

## Purpose
This file is a positive OpenMP compile test for `parallel`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: No `dg-*` directives are embedded in the file body, so behavior is driven mainly by the file name, default testsuite rules, and any compiler flags passed by the surrounding harness.
- OpenMP or transform trigger syntax: `#pragma omp parallel`; `#pragma omp for lastprivate(bork)`.
- Defined functions: `foobar`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `static int bork;`; `void bar(void);`.

## Control Flow
1. `foobar` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel`; `#pragma omp for lastprivate(bork)`. It calls `bar`.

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
