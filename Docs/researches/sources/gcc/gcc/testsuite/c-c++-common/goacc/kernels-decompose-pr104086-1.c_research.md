# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-pr104086-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. The leading comment frames it as: Reduced from 'libgomp.oacc-c-c++-common/declare-vla.c', and then extended. It centers on pragmas such as `#pragma acc data /* { dg-line l_data1 } */`, `#pragma acc kernels /* { dg-line l_compute1 } */`, `#pragma acc kernels /* { dg-line l_compute2 } */`, `#pragma acc kernels /* { dg-line l2_compute1 } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `data`, `kernels`; Notable clauses: `copy`, `gang`; Entry points/helpers: `foo`, `foo2`.

## Control Flow
Defines 2 functions (`foo`, `foo2`). Exercises OpenACC constructs `kernels` x4, `data` x1.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr104086`.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `--param openacc-kernels=decompose`, `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. 12 notes; 1 bogus markers.
