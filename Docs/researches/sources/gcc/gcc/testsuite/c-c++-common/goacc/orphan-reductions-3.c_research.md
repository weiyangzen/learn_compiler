# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/orphan-reductions-3.c

## Purpose
Verify that the error message for gang reduction on orphaned OpenACC loops It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc kernels, acc loop, acc parallel, acc serial. Key clauses under test include reduction, gang, loop.

## Important APIs/Data Structures
Top-level functions: `kernels()`, `parallel()`, `serial()`, `serial_combined()`, `parallel_combined()`, `kernels_combined()`. Directive/API surface: `#pragma acc kernels`, `#pragma acc loop`, `#pragma acc parallel`, `#pragma acc serial`. Important clause/data-shape coverage: `reduction`, `gang`, `loop`.

## Control Flow
The file is organized as 6 helper/test functions (`kernels`, `parallel`, `serial`, `serial_combined`, `parallel_combined`, `kernels_combined`), usually one per variant or regression scenario. Syntactic flow markers in the source include 12 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wopenacc-parallelism" }. Directive expectation mix: `dg-warning` x3, `dg-bogus` x12. Representative signals: `{ dg-additional-options "-Wopenacc-parallelism" }` | `#pragma acc loop gang reduction(+:s1) /* { dg-bogus "gang reduction on an orphan loop" }` | `#pragma acc loop gang reduction(+:s2) /* { dg-bogus "gang reduction on an orphan loop" }` | `#pragma acc loop gang reduction(+:s1) /* { dg-bogus "gang reduction on an orphan loop" }`.
