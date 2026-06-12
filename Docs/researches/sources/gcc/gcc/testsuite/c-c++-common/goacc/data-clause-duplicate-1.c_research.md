# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/data-clause-duplicate-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC data clause diagnostics for array sections and duplicate mappings. It centers on pragmas such as `#pragma acc parallel copy(fp[0:2],fp[0:2]) /* { dg-error "'fp' appears more than once in data clauses" } */`, `#pragma acc kernels present_or_copyin(fp[3]) present_or_copyout(fp[7:4]) /* { dg-error "'fp' appears more than once in data clauses" } */`, `#pragma acc serial present(fp[0:2]) copyin(fp[0:2]) /* { dg-error "'fp' appears more than once in data clauses" } */`, `#pragma acc data create(fp[ :10]) deviceptr(fp) /* { dg-error "'fp' appears more than once in data clauses" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`, `kernels`, `serial`, `data`; Notable clauses: `copyin`, `copy`, `create`, `present`, `deviceptr`, `present_or_copyin`, `present_or_copyout`; Entry points/helpers: `fun`.

## Control Flow
Defines 1 function (`fun`). Exercises OpenACC constructs `data` x2, `parallel` x1, `kernels` x1, `serial` x1. DejaGnu annotations add 5 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
5 errors.
