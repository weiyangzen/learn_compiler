# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/loop-2-kernels.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop directive parsing and semantic checks. The leading comment frames it as: See also "../../gfortran.dg/goacc/loop-2-kernels.f95". It centers on pragmas such as `#pragma acc kernels`, `#pragma acc loop auto`, `#pragma acc loop gang`, `#pragma acc loop gang(5)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`, `kernels loop`; Notable clauses: `gang`, `worker`, `vector`, `seq`, `auto`; Entry points/helpers: `K`.

## Control Flow
Defines 1 function (`K`). Exercises OpenACC constructs `loop` x35, `kernels loop` x22, `kernels` x1. Control skeleton contains 57 `for` loops. DejaGnu annotations add 16 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../gfortran.dg/goacc/loop-2-kernels.f95`.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
16 errors.
