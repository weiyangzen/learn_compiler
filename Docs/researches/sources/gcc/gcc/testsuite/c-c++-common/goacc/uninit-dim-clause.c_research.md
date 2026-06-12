# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/uninit-dim-clause.c

## Purpose
OpenACC testsuite file covering acc parallel, acc kernels. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc kernels. Key clauses under test include gang, num_gangs, worker, num_workers, vector, vector_length.

## Important APIs/Data Structures
Top-level functions: `acc_parallel()`, `acc_kernels()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc kernels`. Important clause/data-shape coverage: `gang`, `num_gangs`, `worker`, `num_workers`, `vector`, `vector_length`.

## Control Flow
The file is organized as 2 helper/test functions (`acc_parallel`, `acc_kernels`), usually one per variant or regression scenario.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Several variables are intentionally left uninitialized to trigger warnings, so unrelated data-flow changes can cause noisy pass/fail flips. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wuninitialized" }; { dg-additional-options "-Wopenacc-parallelism" } for testing/documenting. Directive expectation mix: `dg-warning` x9, `dg-note` x6. Representative signals: `{ dg-additional-options "-Wuninitialized" }` | `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting` | `{ dg-note {'i' was declared here} {} { target *-*-* } .-1 }` | `{ dg-note {'j' was declared here} {} { target *-*-* } .-2 }`.
