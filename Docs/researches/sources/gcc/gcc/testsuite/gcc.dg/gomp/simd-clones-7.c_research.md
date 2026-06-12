# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/simd-clones-7.c

## Purpose
This file is a positive OpenMP compile test for `declare simd notinbranch simdlen`. Its job is to keep GCC accepting the directive spelling, clause expressions, and surrounding declarations used in this case.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile { target i?86-*-* x86_64-*-*. `dg-options` appears 1 time(s): dg-options "-fopenmp -w".
- OpenMP or transform trigger syntax: `#pragma omp declare simd notinbranch simdlen(4)`; `#pragma omp declare simd notinbranch simdlen(4)`.
- Defined functions: `foo`, `bar`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int array[1000];`.

## Control Flow
1. `foo` is a carrier for no explicit loop.
2. `bar` is a carrier for no explicit loop.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- SIMD clauses make the file relevant to both OpenMP front-end handling and vectorizer-facing loop metadata generation.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile { target i?86-*-* x86_64-*-*.
- Compiler flag signal: dg-options "-fopenmp -w".
