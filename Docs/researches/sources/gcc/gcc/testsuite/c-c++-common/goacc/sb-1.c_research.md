# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/sb-1.c

## Purpose
OpenACC testsuite file covering acc parallel, acc kernels, acc serial, acc data. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc kernels, acc serial, acc data. Key clauses under test include loop.

## Important APIs/Data Structures
Top-level functions: `foo()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc kernels`, `#pragma acc serial`, `#pragma acc data`, `#pragma acc loop`. Important clause/data-shape coverage: `loop`.

## Control Flow
Work is concentrated in `foo()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 8 `for` loop(s).

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Skips/target filters: { dg-skip-if "not yet" { c++ } }. Directive expectation mix: `dg-error` x13. Representative signals: `{ dg-skip-if "not yet" { c++ } }` | `goto bad1; // { dg-error "invalid branch to/from OpenACC structured block" }` | `goto bad1; // { dg-error "invalid branch to/from OpenACC structured block" }` | `goto bad1; // { dg-error "invalid branch to/from OpenACC structured block" }`.
