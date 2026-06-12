# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/loop-3-parallel.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop directive parsing and semantic checks. The leading comment frames it as: See also "../../gfortran.dg/goacc/loop-2-parallel-3.f95". It centers on pragmas such as `#pragma acc parallel`, `#pragma acc loop gang(5) // { dg-error "argument not permitted" }`, `#pragma acc loop gang(num:5) // { dg-error "argument not permitted" }`, `#pragma acc loop worker(5) // { dg-error "argument not permitted" }` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `loop`, `parallel loop`; Notable clauses: `gang`, `worker`, `vector`; Entry points/helpers: `f1`, `f2`.

## Control Flow
Defines 2 functions (`f1`, `f2`). Exercises OpenACC constructs `loop` x6, `parallel loop` x6, `parallel` x1. Control skeleton contains 12 `for` loops. DejaGnu annotations add 12 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../gfortran.dg/goacc/loop-2-parallel-3.f95`.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
12 errors.
