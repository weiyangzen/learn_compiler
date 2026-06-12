# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/nested-reductions-2-routine.c

## Purpose
Test erroneous cases of nested 'reduction' clauses. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc loop. Key clauses under test include gang, routine, reduction, loop, collapse.

## Important APIs/Data Structures
Top-level functions: `acc_routine()`. Directive/API surface: `#pragma acc routine`, `#pragma acc loop`. Important clause/data-shape coverage: `gang`, `routine`, `reduction`, `loop`, `collapse`.

## Control Flow
Work is concentrated in `acc_routine()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 30 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: 'gfortran.dg/goacc/nested-reductions-2-routine.f90'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Several variables are intentionally left uninitialized to trigger warnings, so unrelated data-flow changes can cause noisy pass/fail flips. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options -Wuninitialized }. Directive expectation mix: `dg-error` x8, `dg-warning` x20. Representative signals: `{ dg-additional-options -Wuninitialized }` | `{ dg-error "gang reduction on an orphan loop" "" { target *-*-* } .+1 }` | `{ dg-warning {'sum' is used uninitialized} {} { target *-*-* } .-1 }` | `#pragma acc loop // { dg-warning "nested loop in reduction needs reduction clause for .sum." }`.
