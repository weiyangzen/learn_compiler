# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/loop-2-parallel.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop directive parsing and semantic checks. The leading comment frames it as: See also "../../gfortran.dg/goacc/loop-2-parallel.f95". It centers on pragmas such as `#pragma acc parallel`, `#pragma acc loop auto`, `#pragma acc loop gang`, `#pragma acc loop gang(static:5)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `loop`, `parallel loop`; Notable clauses: `gang`, `worker`, `vector`, `seq`, `auto`; Entry points/helpers: `P`.

## Control Flow
Defines 1 function (`P`). Exercises OpenACC constructs `loop` x29, `parallel loop` x17, `parallel` x1. Control skeleton contains 47 `for` loops. DejaGnu annotations add 20 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../gfortran.dg/goacc/loop-2-parallel.f95`.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
20 errors.
