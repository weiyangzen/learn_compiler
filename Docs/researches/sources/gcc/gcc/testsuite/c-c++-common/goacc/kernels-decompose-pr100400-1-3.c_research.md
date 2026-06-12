# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-pr100400-1-3.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. It centers on pragmas such as `#pragma acc kernels /* { dg-line l_compute1 } */`, `#pragma acc loop independent /* { dg-line l_loop_c1 } */`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `copy`, `if`, `gang`, `vector`, `independent`, `private`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `kernels` x1, `loop` x1. Control skeleton contains 1 `for` loop.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `--param openacc-kernels=decompose`, `-fchecking`, `-fcompare-debug`, `-O1`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr100400`.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `--param openacc-kernels=decompose`, `-fchecking`, `-fcompare-debug`, `-O1`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. 9 notes; 1 optimized markers; 5 bogus markers.
