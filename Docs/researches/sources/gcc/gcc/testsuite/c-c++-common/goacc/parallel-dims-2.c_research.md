# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/parallel-dims-2.c

## Purpose
Invalid use of OpenACC parallelism dimensions clauses: 'num_gangs', It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc kernels, acc parallel. Key clauses under test include gang, num_gangs, worker, num_workers, vector, vector_length, declare.

## Important APIs/Data Structures
Top-level functions: `f()`. Directive/API surface: `#pragma acc kernels`, `#pragma acc parallel`. Important clause/data-shape coverage: `gang`, `num_gangs`, `worker`, `num_workers`, `vector`, `vector_length`, `declare`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: '../../gfortran.dg/goacc/parallel-dims-2.f90'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x97, `dg-warning` x14, `dg-bogus` x6. Representative signals: `#pragma acc kernels num_gangs /* { dg-error "expected '\\(' before end of line" }` | `#pragma acc kernels num_workers /* { dg-error "expected '\\(' before end of line" }` | `#pragma acc kernels vector_length /* { dg-error "expected '\\(' before end of line" }` | `#pragma acc parallel num_gangs /* { dg-error "expected '\\(' before end of line" }`.
