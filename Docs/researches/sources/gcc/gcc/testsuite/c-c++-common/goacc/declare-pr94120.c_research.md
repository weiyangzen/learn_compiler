# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/declare-pr94120.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `declare` clause acceptance and diagnostics. The leading comment frames it as: PR middle-end/94120. It centers on pragmas such as `#pragma acc declare copy(foo) /* { dg-error "'foo' must be a variable declared in the same scope as '#pragma acc declare'" } */`, `#pragma acc data`, `#pragma acc declare copy(B) /* { dg-error "'B' must be a variable declared in the same scope as '#pragma acc declare'" } */`.

## Important APIs/Data Structures
OpenACC constructs: `declare`, `data`; Notable clauses: `copy`; Entry points/helpers: `foo`, `f_data`.

## Control Flow
Defines 2 functions (`foo`, `f_data`). Exercises OpenACC constructs `declare` x2, `data` x1. Control skeleton contains 1 `for` loop. DejaGnu annotations add 2 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Tracks regression history for `pr94120`.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
Contains `dg-do compile`. 2 errors.
