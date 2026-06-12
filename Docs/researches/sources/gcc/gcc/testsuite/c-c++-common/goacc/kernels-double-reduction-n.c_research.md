# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-double-reduction-n.c

## Purpose
The file is a focused GCC testsuite case for reduction semantics across nested OpenACC loops and kernels. The leading comment frames it as: Check that only one loop is analyzed, and that it can be parallelized. It centers on pragmas such as `#pragma acc kernels copyin (a[0:n]) copy (sum) /* { dg-message "optimized: assigned OpenACC gang loop parallelism" } */`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `copyin`, `copy`, `if`, `gang`; Compile-time constants/macros: `N`; Entry points/helpers: `__attribute__`, `foo`.

## Control Flow
Defines 2 functions (`__attribute__`, `foo`). Exercises OpenACC constructs `kernels` x1. Control skeleton contains 2 `for` loops, 1 conditional. DejaGnu annotations add 5 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Includes `<stdlib.h>`; Uses macros `N`; Requests compiler options such as `-O2`, `-fopt-info-optimized-omp`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`; Touches C runtime helpers `abort`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `parloops1`, `optimized`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-O2`, `-fopt-info-optimized-omp`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`. 5 final scans.
