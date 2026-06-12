# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-pr104774-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. It centers on pragmas such as `#pragma acc kernels /* { dg-line l_compute1 } */`, `#pragma acc loop seq /* { dg-line l_loop_k1 } */`, `#pragma acc loop independent reduction(+: arr_0) /* { dg-line l_loop_k2 } */`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `copy`, `if`, `reduction`, `gang`, `vector`, `seq`, `independent`, `private`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `loop` x2, `kernels` x1. Control skeleton contains 2 `for` loops.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr104774`.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. 10 notes; 2 optimized markers.
