# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/default-4.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `default` clause parsing and semantic checks. The leading comment frames it as: OpenACC default clause inside data construct. It centers on pragmas such as `#pragma acc data copyin (f1_a) copyout (f1_b)`, `#pragma acc kernels`, `#pragma acc parallel`, `#pragma acc serial` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `data`, `kernels`, `parallel`, `serial`; Notable clauses: `copyin`, `copyout`, `present`, `default`; Entry points/helpers: `f1`, `f2`, `f2_`, `f3`, `f3_`.

## Control Flow
Defines 5 functions (`f1`, `f2`, `f2_`, `f3`, `f3_`). Exercises OpenACC constructs `data` x5, `kernels` x5, `parallel` x5, `serial` x5. DejaGnu annotations add 20 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-fdump-tree-gimple`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `gimple`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-fdump-tree-gimple`. 20 final scans.
