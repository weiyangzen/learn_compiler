# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/note-parallelism.c

## Purpose
Test the output of "-fopt-info-optimized-omp". The source mostly exercises acceptance of valid directive combinations. The main directive surface is acc parallel, acc loop. Key clauses under test include seq, loop, gang, worker, vector.

## Important APIs/Data Structures
Top-level functions: `main()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc loop`. Important clause/data-shape coverage: `seq`, `loop`, `gang`, `worker`, `vector`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 33 `for` loop(s).

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: "../../gfortran.dg/goacc/note-parallelism.f90"..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fopt-info-optimized-omp" }. Directive expectation mix: `dg-message` x31. Representative signals: `{ dg-additional-options "-fopt-info-optimized-omp" }` | `#pragma acc parallel loop seq /* { dg-message "optimized: assigned OpenACC seq loop parallelism" }` | `#pragma acc parallel loop gang /* { dg-message "optimized: assigned OpenACC gang loop parallelism" }` | `#pragma acc parallel loop worker /* { dg-message "optimized: assigned OpenACC worker loop parallelism" }`.
