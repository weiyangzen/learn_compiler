# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/parallel-dims-1.c

## Purpose
Valid use of OpenACC parallelism dimensions clauses: num_gangs, num_workers, It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc kernels, acc parallel. Key clauses under test include gang, worker, vector, num_gangs, num_workers, vector_length.

## Important APIs/Data Structures
Top-level functions: `f()`. Directive/API surface: `#pragma acc kernels`, `#pragma acc parallel`. Important clause/data-shape coverage: `gang`, `worker`, `vector`, `num_gangs`, `num_workers`, `vector_length`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wopenacc-parallelism" } for testing/documenting. Directive expectation mix: `dg-bogus` x3. Representative signals: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting` | `{ dg-bogus "warning: region is gang partitioned but does not contain gang partitioned code" "TODO runtime" { xfail *-*-* } .-1 }` | `{ dg-bogus "warning: region is worker partitioned but does not contain worker partitioned code" "TODO runtime" { xfail *-*-* } .-2 }` | `{ dg-bogus "warning: region is vector partitioned but does not contain vector partitioned code" "TODO runtime" { xfail *-*-* } .-3 }`.
