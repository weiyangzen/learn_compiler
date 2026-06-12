# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. The leading comment frames it as: Test OpenACC 'kernels' construct decomposition. It centers on pragmas such as `#pragma acc routine gang`, `#pragma acc routine worker`, `#pragma acc routine vector`, `#pragma acc routine seq` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `routine`, `kernels`, `kernels loop`, `loop`; Notable clauses: `copy`, `if`, `gang`, `worker`, `vector`, `seq`, `independent`, `private`; Compile-time constants/macros: `N`; Entry points/helpers: `main`.

## Control Flow
Defines 1 function (`main`). Exercises OpenACC constructs `loop` x10, `kernels` x9, `routine` x4, `kernels loop` x1. Control skeleton contains 13 `for` loops, 2 conditionals. DejaGnu annotations add 1 warning assertion.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Uses macros `N`; Requests compiler options such as `-fopt-info-omp-all`, `--param=openacc-kernels=decompose`, `-O2`, `--param=openacc-privatization=noisy`, `-Wopenacc-parallelism`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../gfortran.dg/goacc/kernels-decompose-2.f95`.

## Risks
Warning production is fragile across optimization and data-flow changes; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `-fopt-info-omp-all`, `--param=openacc-kernels=decompose`, `-O2`, `--param=openacc-privatization=noisy`, `-Wopenacc-parallelism`. 1 warnings; 65 notes; 1 missed-optimization markers; 17 optimized markers; 1 bogus markers.
