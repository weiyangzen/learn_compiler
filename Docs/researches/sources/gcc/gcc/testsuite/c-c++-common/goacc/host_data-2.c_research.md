# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/host_data-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `host_data use_device` lowering and runtime mapping behavior. The leading comment frames it as: Test invalid use of host_data directive. It centers on pragmas such as `#pragma acc host_data use_device(v0) /* { dg-error "expected declaration specifiers before" } */`, `#pragma acc host_data copy(v2)`, `#pragma acc host_data use_device(v2)`, `#pragma acc host_data use_device(v0)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `host_data`, `enter data`, `exit data`, `data`, `parallel`; Notable clauses: `copyin`, `copyout`, `copy`, `delete`, `present`, `firstprivate`, `use_device`; Entry points/helpers: `f`, `f2`, `f3`, `f4`.

## Control Flow
Defines 4 functions (`f`, `f2`, `f3`, `f4`). Exercises OpenACC constructs `host_data` x8, `data` x2, `parallel` x2, `enter data` x1, `exit data` x1. DejaGnu annotations add 11 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Also depends on libgomp/OpenACC runtime mapping semantics when executed.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; runtime mapping behavior differs between mapped and unmapped pointers, so execution semantics can fail even when parsing succeeds.

## Test/Build Signals
11 errors.
