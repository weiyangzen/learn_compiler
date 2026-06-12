# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/declare-pr90861.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `declare` clause acceptance and diagnostics. The leading comment frames it as: Verify that OpenACC 'declare' cleans up for VLAs. It centers on pragmas such as `#pragma acc declare copy(A_f1)`, `#pragma acc declare copy(A_f2)`.

## Important APIs/Data Structures
OpenACC constructs: `declare`; Notable clauses: `copy`; Compile-time constants/macros: `N_f1`; Entry points/helpers: `f1`, `f2`.

## Control Flow
Defines 2 functions (`f1`, `f2`). Exercises OpenACC constructs `declare` x2. DejaGnu annotations add 4 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Uses macros `N_f1`; Requests compiler options such as `-fdump-tree-gimple`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr90861`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping.

## Test/Build Signals
Extra compile flags: `-fdump-tree-gimple`. 4 final scans.
