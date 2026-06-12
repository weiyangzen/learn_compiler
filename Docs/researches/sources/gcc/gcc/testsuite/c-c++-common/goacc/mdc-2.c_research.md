# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/mdc-2.c

## Purpose
The file is a focused GCC testsuite case for manual deep copy attach/detach lowering. The leading comment frames it as: Test OpenACC's support for manual deep copy, including the attach and detach clauses. It centers on pragmas such as `#pragma acc enter data copyin(s) detach(z) /* { dg-error ".detach. is not valid for" } */`, `#pragma acc data copy(s.a[0:10]) copy(z[0:10])`, `#pragma acc parallel loop attach(s.e) detach(s.b) /* { dg-error ".detach. is not valid for" } */`, `#pragma acc enter data attach(a) detach(s.c) /* { dg-error ".detach. is not valid for" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `enter data`, `data`, `parallel loop`, `exit data`; Notable clauses: `copyin`, `copy`, `delete`, `attach`, `detach`; Data shapes: `struct foo`; Entry points/helpers: `t1`.

## Control Flow
Defines 1 function (`t1`). Exercises OpenACC constructs `enter data` x10, `exit data` x10, `data` x2, `parallel loop` x1. Control skeleton contains 1 `for` loop. DejaGnu annotations add 29 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Also depends on libgomp/OpenACC runtime mapping semantics when executed.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; manual deep-copy handling is sensitive to pointer-shape lowering and runtime attach bookkeeping.

## Test/Build Signals
29 errors.
