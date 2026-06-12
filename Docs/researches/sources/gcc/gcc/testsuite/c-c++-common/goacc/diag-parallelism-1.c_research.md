# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/diag-parallelism-1.c

## Purpose
The file is a focused GCC testsuite case for compiler parallelism diagnostics for OpenACC regions. It centers on pragmas such as `#pragma acc parallel num_gangs (1)`, `#pragma acc loop gang`, `#pragma acc parallel num_workers (1)`, `#pragma acc loop worker` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `loop`; Notable clauses: `gang`, `worker`, `vector`, `num_gangs`, `num_workers`, `vector_length`; Entry points/helpers: `f1`, `f2`.

## Control Flow
Defines 2 functions (`f1`, `f2`). Exercises OpenACC constructs `parallel` x12, `loop` x12. Control skeleton contains 12 `for` loops. DejaGnu annotations add 12 warning assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-Wopenacc-parallelism`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Warning production is fragile across optimization and data-flow changes.

## Test/Build Signals
Extra compile flags: `-Wopenacc-parallelism`. 12 warnings.
