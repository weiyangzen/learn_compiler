# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/loop-shape.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop directive parsing and semantic checks. The leading comment frames it as: Exercise *_parser_oacc_shape_clause by checking various combinations of gang, worker and vector clause arguments. It centers on pragmas such as `#pragma acc kernels`, `#pragma acc loop gang worker vector`, `#pragma acc kernels`, `#pragma acc loop gang(26)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `gang`, `worker`, `vector`; Entry points/helpers: `main`.

## Control Flow
Defines 1 function (`main`). Exercises OpenACC constructs `kernels` x61, `loop` x61. Control skeleton contains 61 `for` loops. DejaGnu annotations add 33 expected compile-time error assertions, 1 warning assertion.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; warning production is fragile across optimization and data-flow changes; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Contains `dg-do compile`. 33 errors; 1 warnings.
