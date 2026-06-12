# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/uninit-firstprivate-clause.c

## Purpose
OpenACC testsuite file covering acc parallel, acc serial. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc serial. Key clauses under test include private, firstprivate.

## Important APIs/Data Structures
Top-level functions: `foo_parallel()`, `foo_serial()`, `foo2_parallel()`, `foo2_serial()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc serial`. Important clause/data-shape coverage: `private`, `firstprivate`.

## Control Flow
The file is organized as 4 helper/test functions (`foo_parallel`, `foo_serial`, `foo2_parallel`, `foo2_serial`), usually one per variant or regression scenario.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Several variables are intentionally left uninitialized to trigger warnings, so unrelated data-flow changes can cause noisy pass/fail flips. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wuninitialized" }. Directive expectation mix: `dg-warning` x2, `dg-note` x2. Representative signals: `{ dg-do compile }` | `{ dg-additional-options "-Wuninitialized" }` | `{ dg-note {'i' was declared here} {} { target *-*-* } .-1 }` | `#pragma acc parallel firstprivate (i) /* { dg-warning "is used uninitialized" }`.
