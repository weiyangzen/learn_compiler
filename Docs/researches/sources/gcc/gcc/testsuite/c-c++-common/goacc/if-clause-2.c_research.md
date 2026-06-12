# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/if-clause-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `if` clause acceptance and lowering. The leading comment frames it as: See also 'self-clause-2.c'. It centers on pragmas such as `#pragma acc parallel if(c) copy(c)`, `#pragma acc kernels if(c) copy(c)`, `#pragma acc serial if(c) copy(c)`, `#pragma acc data if(c) copy(c)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `kernels`, `serial`, `data`, `update`; Notable clauses: `copy`, `if`, `async`, `num_gangs`; Entry points/helpers: `f`.

## Control Flow
Defines 1 function (`f`). Exercises OpenACC constructs `parallel` x1, `kernels` x1, `serial` x1, `data` x1, `update` x1. Control skeleton contains 5 conditionals. DejaGnu annotations add 3 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-fdump-tree-gimple`, `--param=openacc-kernels=decompose`, `-fdump-tree-omp_oacc_kernels_decompose`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `self-clause-2.c`; Integrates with dump-based validation for passes/files `gimple`, `omp_oacc_kernels_decompose`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-fdump-tree-gimple`, `--param=openacc-kernels=decompose`, `-fdump-tree-omp_oacc_kernels_decompose`. 3 final scans.
