# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/parallel-3.c

## Purpose
This file is an executable OpenMP regression centered on `parallel shared`. It uses a small runtime harness to make sure the transformed region still computes the expected result with OpenMP enabled.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile.
- OpenMP or transform trigger syntax: `#pragma omp parallel shared(d) private(i) num_threads (4 + i)`.
- Defined functions: `main`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `extern int printf (const char *, ...);`.

## Control Flow
1. `main` is a carrier for no explicit loop. The body carries `#pragma omp parallel shared(d) private(i) num_threads (4 + i)`. It calls `printf`.
2. `main` acts as the observable endpoint: it initializes data, invokes the kernel under test, and aborts when a transform changes the expected result.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Extern declarations such as `printf` are harness hooks for side effects or abort-style validation, not deep subsystem dependencies.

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
- Where `main` is present, a successful compile is only part of the signal; the executable must also preserve the expected value and avoid `abort()`.
