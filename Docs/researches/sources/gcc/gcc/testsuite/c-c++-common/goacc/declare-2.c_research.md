# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/declare-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `declare` clause acceptance and diagnostics. The leading comment frames it as: Test invalid use of the OpenACC 'declare' directive. It centers on pragmas such as `#pragma acc declare /* { dg-error "no valid clauses" } */`, `#pragma acc declare create(undeclared) /* { dg-error "undeclared" } */`, `#pragma acc declare create(v0[1:3]) /* { dg-error "array section" } */`, `#pragma acc declare create(v1, v1) /* { dg-error "more than once" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `declare`, `data`; Notable clauses: `copyin`, `copyout`, `copy`, `create`, `present`, `deviceptr`, `device_resident`, `link`, `present_or_copyin`, `present_or_create`, `present_or_copy`, `present_or_copyout`; Entry points/helpers: `f`, `f_data`, `f_pr90868`, `f_pr90868_2`, `f_pr90868_data`.

## Control Flow
Defines 5 functions (`f`, `f_data`, `f_pr90868`, `f_pr90868_2`, `f_pr90868_data`). Exercises OpenACC constructs `declare` x51, `data` x2. DejaGnu annotations add 42 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
42 errors.
