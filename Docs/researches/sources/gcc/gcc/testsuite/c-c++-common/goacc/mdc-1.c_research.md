# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/mdc-1.c

## Purpose
The file is a focused GCC testsuite case for manual deep copy attach/detach lowering. The leading comment frames it as: Test OpenACC's support for manual deep copy, including the attach and detach clauses. It centers on pragmas such as `#pragma acc enter data copyin(s)`, `#pragma acc data copy(s.a[0:10]) copy(z[0:10])`, `#pragma acc parallel loop attach(s.e)`, `#pragma acc enter data attach(a)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `enter data`, `data`, `parallel loop`, `exit data`; Notable clauses: `copyin`, `copy`, `delete`, `if`, `finalize`, `attach`, `detach`; Data shapes: `struct foo`; Entry points/helpers: `t1`.

## Control Flow
Defines 1 function (`t1`). Exercises OpenACC constructs `exit data` x5, `enter data` x4, `data` x2, `parallel loop` x1. Control skeleton contains 1 `for` loop. DejaGnu annotations add 1 warning assertion, 12 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-fdump-tree-omplower`; Also depends on libgomp/OpenACC runtime mapping semantics when executed.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `omplower`.

## Risks
Warning production is fragile across optimization and data-flow changes; dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping; manual deep-copy handling is sensitive to pointer-shape lowering and runtime attach bookkeeping.

## Test/Build Signals
Contains `dg-do compile`. Contains `dg-skip-if`. Extra compile flags: `-fdump-tree-omplower`. 1 warnings; 1 notes; 12 final scans.
