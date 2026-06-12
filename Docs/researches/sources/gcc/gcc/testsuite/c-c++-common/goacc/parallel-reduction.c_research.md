# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/parallel-reduction.c

## Purpose
OpenACC testsuite file covering acc data, acc parallel. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc data, acc parallel. Key clauses under test include copy, reduction, gang, num_gangs.

## Important APIs/Data Structures
Top-level functions: `main()`. Directive/API surface: `#pragma acc data`, `#pragma acc parallel`. Important clause/data-shape coverage: `copy`, `reduction`, `gang`, `num_gangs`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wopenacc-parallelism" } for testing/documenting. Directive expectation mix: `dg-bogus` x1. Representative signals: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting` | `{ dg-bogus "warning: region is gang partitioned but does not contain gang partitioned code" "TODO 'reduction'" { xfail *-*-* } .-1 }`.
