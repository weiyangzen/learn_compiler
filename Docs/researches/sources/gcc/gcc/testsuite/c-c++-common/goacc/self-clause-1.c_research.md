# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/self-clause-1.c

## Purpose
OpenACC testsuite file covering acc parallel, acc kernels, acc serial. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc kernels, acc serial. Key clauses under test include self.

## Important APIs/Data Structures
Top-level functions: `f()`. Data structures under test: `struct type`. Directive/API surface: `#pragma acc parallel`, `#pragma acc kernels`, `#pragma acc serial`. Important clause/data-shape coverage: `self`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: 'if-clause-1.c'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x12. Representative signals: `#pragma acc parallel self(0) self(b) /* { dg-error "too many 'self' clauses" }` | `#pragma acc parallel self self(b) /* { dg-error "too many 'self' clauses" }` | `{ dg-error {used struct type value where scalar is required} {} { target c } .-1 }` | `{ dg-error {could not convert '\* p' from 'f\(int\)::<unnamed struct>' to 'bool'} {} { target c++ } .-2 }`.
