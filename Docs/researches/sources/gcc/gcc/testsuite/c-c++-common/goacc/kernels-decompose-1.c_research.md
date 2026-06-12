# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-decompose-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` decomposition into lowered compute/data regions. The leading comment frames it as: Test OpenACC 'kernels' construct decomposition. It centers on pragmas such as `#pragma acc kernels copyin(a[0:N]) copy(sum) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc loop independent /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc loop /* { dg-line l_loop_i[incr c_loop_i] } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `copyin`, `copy`, `if`, `async`, `gang`, `vector`, `seq`, `auto`, `independent`, `num_gangs`, `private`, `firstprivate`; Compile-time constants/macros: `N`; Entry points/helpers: `main`.

## Control Flow
Defines 1 function (`main`). Exercises OpenACC constructs `loop` x12, `kernels` x1. Control skeleton contains 4 `for` loops, 1 conditional. DejaGnu annotations add 15 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Uses macros `N`; Requests compiler options such as `-fopt-info-omp-all`, `-fdump-tree-gimple`, `--param=openacc-kernels=decompose`, `-fdump-tree-omp_oacc_kernels_decompose`, `--param=openacc-privatization=noisy`, `-Wopenacc-parallelism`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../gfortran.dg/goacc/kernels-decompose-1.f95`; Integrates with dump-based validation for passes/files `gimple`, `omp_oacc_kernels_decompose`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-fopt-info-omp-all`, `-fdump-tree-gimple`, `--param=openacc-kernels=decompose`, `-fdump-tree-omp_oacc_kernels_decompose`, `--param=openacc-privatization=noisy`, `-Wopenacc-parallelism`. 10 notes; 1 missed-optimization markers; 4 optimized markers; 1 bogus markers; 15 final scans.
