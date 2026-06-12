# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/loop-auto-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop directive parsing and semantic checks. It centers on pragmas such as `#pragma acc parallel num_gangs (10) num_workers(32) vector_length(32)`, `#pragma acc loop tile(*) gang vector`, `#pragma acc loop tile(*)`, `#pragma acc loop tile(*) gang` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `loop`; Notable clauses: `gang`, `worker`, `vector`, `auto`, `num_gangs`, `num_workers`, `vector_length`, `tile`; Entry points/helpers: `Ok`, `Bad`.

## Control Flow
Defines 2 functions (`Ok`, `Bad`). Exercises OpenACC constructs `loop` x21, `parallel` x2. Control skeleton contains 21 `for` loops. DejaGnu annotations add 2 expected compile-time error assertions, 4 warning assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; warning production is fragile across optimization and data-flow changes.

## Test/Build Signals
2 errors; 4 warnings.
