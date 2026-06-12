# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-alias.c

## Purpose
The file is a focused GCC testsuite case for alias analysis around OpenACC kernels mappings. The leading comment frames it as: The xfails occur due to the OpenACC 2.5 data semantics. It centers on pragmas such as `#pragma acc kernels copyin (a) create (b) copyout (c) copy (d)`.

## Important APIs/Data Structures
OpenACC constructs: `kernels`; Notable clauses: `copyin`, `copyout`, `copy`, `create`; Compile-time constants/macros: `N`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `kernels` x1. DejaGnu annotations add 6 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Uses macros `N`; Requests compiler options such as `-O2`, `-fdump-tree-ealias-all`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `ealias`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-O2`, `-fdump-tree-ealias-all`. 6 final scans.
