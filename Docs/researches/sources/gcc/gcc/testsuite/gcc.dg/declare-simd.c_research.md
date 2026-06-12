# Research: sources/gcc/gcc/testsuite/gcc.dg/declare-simd.c

## Purpose
This file is a GCC testsuite case for C declaration parsing and semantic analysis. It uses array typing or indexing, SIMD cloning attributes to keep the stimulus small while forcing the compiler to exercise the `declare-simd.c` scenario.

## Important APIs/Data Structures
- Function definitions: fn1
- Function declarations only: fn2
- Top-level objects or constants: float *a, *b

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `for`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O3 -fopenmp-simd" } */
