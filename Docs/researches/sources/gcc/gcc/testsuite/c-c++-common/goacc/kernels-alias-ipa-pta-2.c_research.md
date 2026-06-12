# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-alias-ipa-pta-2.c

## Purpose
The file is a focused GCC testsuite case for alias analysis around OpenACC kernels mappings. The leading comment frames it as: XFAIL: see PR middle-end/95622; fails if ENABLE_OFFLOAD is set. It centers on pragmas such as `#pragma acc kernels pcopyout (a[0:N], b[0:N], c[0:N])`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `if`; Compile-time constants/macros: `N`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `kernels` x1. DejaGnu annotations add 3 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Uses macros `N`; Requests compiler options such as `-O2`, `-fipa-pta -fdump-tree-optimized`; Touches C runtime helpers `malloc`, `free`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `optimized`; Its filename ties the expectation specifically to interprocedural points-to analysis.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-O2`, `-fipa-pta -fdump-tree-optimized`. 3 final scans.
