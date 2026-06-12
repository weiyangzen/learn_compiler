# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-pr100280-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. The leading comment frames it as: Reduced from 'libgomp.oacc-c-c++-common/kernels-loop-2.c'. It centers on pragmas such as `#pragma acc kernels /* { dg-line l_k_1 } */`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `if`, `seq`.

## Control Flow
Exercises OpenACC constructs `kernels` x1. Control skeleton contains 1 `for` loop.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr100280`.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. 4 notes; 1 optimized markers; 1 bogus markers.
