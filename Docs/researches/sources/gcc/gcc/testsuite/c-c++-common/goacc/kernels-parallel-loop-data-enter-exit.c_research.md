# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-parallel-loop-data-enter-exit.c

## Purpose
The file is a focused GCC testsuite case for interaction between data regions and kernels/parallel loops. The leading comment frames it as: Check that only two loops are analyzed, and that both can be parallelized. It centers on pragmas such as `#pragma acc enter data create (a[0:N], b[0:N], c[0:N])`, `#pragma acc kernels present (a[0:N])`, `#pragma acc parallel present (b[0:N])`, `#pragma acc loop` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `enter data`, `kernels`, `parallel`, `loop`, `exit data`; Notable clauses: `copyout`, `create`, `present`, `if`, `firstprivate`; Compile-time constants/macros: `N`, `COUNTERTYPE`; Entry points/helpers: `main`.

## Control Flow
Defines 1 function (`main`). Exercises OpenACC constructs `kernels` x2, `enter data` x1, `parallel` x1, `loop` x1, `exit data` x1. Control skeleton contains 4 `for` loops, 1 conditional. DejaGnu annotations add 6 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Includes `<stdlib.h>`; Uses macros `N`, `COUNTERTYPE`; Requests compiler options such as `-O2`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`; Touches C runtime helpers `malloc`, `free`, `abort`; Also depends on libgomp/OpenACC runtime mapping semantics when executed.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `parloops1`, `optimized`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `-O2`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`. 6 final scans.
