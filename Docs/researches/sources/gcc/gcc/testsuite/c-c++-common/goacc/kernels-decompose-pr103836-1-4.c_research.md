# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-pr103836-1-4.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. It centers on pragmas such as `#pragma acc kernels /* { dg-line l_compute1 } */`, `#pragma acc loop /* { dg-line l_loop_i1 } */`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `gang`, `seq`, `private`; Entry points/helpers: `f_acc_kernels`.

## Control Flow
Defines 1 function (`f_acc_kernels`). Exercises OpenACC constructs `kernels` x1, `loop` x1. Control skeleton contains 1 `for` loop.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `--param openacc-kernels=decompose`, `-g -fcompare-debug`, `-O1`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr103836`.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `--param openacc-kernels=decompose`, `-g -fcompare-debug`, `-O1`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. 4 notes; 1 optimized markers; 3 bogus markers.
