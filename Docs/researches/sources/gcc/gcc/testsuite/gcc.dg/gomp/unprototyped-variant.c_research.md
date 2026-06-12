# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/unprototyped-variant.c

## Purpose
This file is a positive OpenMP compile test for `declare variant`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: `dg-additional-options` appears 1 time(s): dg-additional-options "-std=gnu90".
- OpenMP or transform trigger syntax: `#pragma omp declare variant(g2) match(construct={dispatch}) append_args(interop(target,targetsync)) /* { dg-message "'append_args' with unprototyped base function" } */`; `#pragma omp dispatch interop(obj6)`.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `} omp_interop_t;`; `void g2();`; `void f2();`.
- Named types: `omp_interop_t`. These types shape pointer, matrix, reduction, or array contracts the compiler reasons about.

## Control Flow
1. `foo` is a carrier for no explicit loop. The body carries `#pragma omp dispatch interop(obj6)`. It calls `f2`.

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
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Compiler flag signal: dg-additional-options "-std=gnu90".
