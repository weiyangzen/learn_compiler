# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-nohost-2.c

## Purpose
Test OpenACC 'routine' with 'nohost' clause, invalid use. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine. Key clauses under test include nohost, routine.

## Important APIs/Data Structures
Top-level functions: `THREE_1()`, `NOTHING_1()`, `ADD_1()`, `THREE_2()`, `NOTHING_2()`, `ADD_2()`. Directive/API surface: `#pragma acc routine`. Important clause/data-shape coverage: `nohost`, `routine`.

## Control Flow
The file is organized as 6 helper/test functions (`THREE_1`, `NOTHING_1`, `ADD_1`, `THREE_2`, `NOTHING_2`, `ADD_2`), usually one per variant or regression scenario. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x14, `dg-note` x6. Representative signals: `#pragma acc routine /* { dg-note {\.\.\. without 'nohost' clause near to here} }` | `nohost /* { dg-error {incompatible 'nohost' clause when applying '#pragma acc routine' to '[^']*THREE_1[^']*', which has already been marked with an OpenACC 'routine' directive} }` | `nohost /* { dg-error {incompatible 'nohost' clause when applying '#pragma acc routine' to '[^']*THREE_1[^']*', which has already been marked with an OpenACC 'routine' directive} }` | `#pragma acc routine /* { dg-note {\.\.\. without 'nohost' clause near to here} }`.
