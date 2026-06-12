# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-counter-var-redundant-load.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` construct lowering and analysis. The leading comment frames it as: We're expecting: .omp_data_i_10 = &.omp_data_arr.3; _11 = .omp_data_i_10->ii; _11 = 0; _15 = .omp_data_i_10->c; c.1_16 = *_15; Check that there's only one load from anonymous ssa-name (which we assume to be the one to read c), and that there's no such load for ii. It centers on pragmas such as `#pragma acc kernels copyout (c[0:N])`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `copyout`; Compile-time constants/macros: `N`, `COUNTERTYPE`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `kernels` x1. Control skeleton contains 1 `for` loop. DejaGnu annotations add 1 final dump scan.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Includes `<stdlib.h>`; Uses macros `N`, `COUNTERTYPE`; Requests compiler options such as `-O2`, `-fdump-tree-dom3`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `dom3`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-O2`, `-fdump-tree-dom3`. 1 final scans.
