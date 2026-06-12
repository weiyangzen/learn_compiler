# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-alias-8.c

## Purpose
The file is a focused GCC testsuite case for alias analysis around OpenACC kernels mappings. The leading comment frames it as: Only the omp_data_i related loads should be annotated with cliques. Note ccp can remove one of the omp_data_i loads which is why there is there only one clique base still there. It centers on pragmas such as `#pragma acc kernels deviceptr (p) pcopy(a[0:n])`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `deviceptr`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `kernels` x1. DejaGnu annotations add 2 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-O2`, `-fdump-tree-ealias-all`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `ealias`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-O2`, `-fdump-tree-ealias-all`. 2 final scans.
