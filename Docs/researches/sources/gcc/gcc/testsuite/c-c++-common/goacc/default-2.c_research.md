# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/default-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `default` clause parsing and semantic checks. The leading comment frames it as: OpenACC default clause: invalid syntax. It centers on pragmas such as `#pragma acc kernels default /* { dg-error "expected .\\(. before end of line" } */`, `#pragma acc parallel default /* { dg-error "expected .\\(. before end of line" } */`, `#pragma acc serial default /* { dg-error "expected .\\(. before end of line" } */`, `#pragma acc kernels default ( /* { dg-error "expected .none. or .present. before end of line" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `parallel`, `serial`; Notable clauses: `present`, `default`, `private`, `firstprivate`; Entry points/helpers: `f1`.

## Control Flow
Defines 1 function (`f1`). Exercises OpenACC constructs `kernels` x11, `parallel` x11, `serial` x11. DejaGnu annotations add 33 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
33 errors.
