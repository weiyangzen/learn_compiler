# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/executeables-1.c

## Purpose
The file is a focused GCC testsuite case for statement-placement diagnostics for executable OpenACC directives. It centers on pragmas such as `#pragma acc update host (x[0:N]) /* { dg-error "may only be used in compound statements" } */`, `#pragma acc update host (x[0:N]) /* { dg-error "may only be used in compound statements" } */`, `#pragma acc enter data create (x[0:N])`, `#pragma acc update host (x[0:N]) /* { dg-error "may only be used in compound statements" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `update`, `enter data`, `wait`, `exit data`; Notable clauses: `create`, `delete`, `if`, `wait`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `enter data` x7, `update` x4, `wait` x3, `exit data` x3. Control skeleton contains 9 conditionals, 5 `while` loops. DejaGnu annotations add 13 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Also depends on libgomp/OpenACC runtime mapping semantics when executed.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
Contains `dg-do compile`. 13 errors.
