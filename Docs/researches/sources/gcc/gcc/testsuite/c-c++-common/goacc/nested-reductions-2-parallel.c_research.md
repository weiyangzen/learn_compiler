# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/nested-reductions-2-parallel.c

## Purpose
Test erroneous cases of nested 'reduction' clauses. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc loop. Key clauses under test include reduction, loop, collapse.

## Important APIs/Data Structures
Top-level functions: `acc_parallel()`, `acc_parallel_loop()`, `acc_parallel_reduction()`, `acc_parallel_loop_reduction()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc loop`. Important clause/data-shape coverage: `reduction`, `loop`, `collapse`.

## Control Flow
The file is organized as 4 helper/test functions (`acc_parallel`, `acc_parallel_loop`, `acc_parallel_reduction`, `acc_parallel_loop_reduction`), usually one per variant or regression scenario. Syntactic flow markers in the source include 122 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: 'gfortran.dg/goacc/nested-reductions-2-parallel.f90'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Several variables are intentionally left uninitialized to trigger warnings, so unrelated data-flow changes can cause noisy pass/fail flips. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options -Wuninitialized }. Directive expectation mix: `dg-warning` x114. Representative signals: `{ dg-additional-options -Wuninitialized }` | `{ dg-warning {'sum' is used uninitialized} TODO { xfail *-*-* } .-2 }` | `{ dg-warning {'diff' is used uninitialized} TODO { xfail *-*-* } .-3 }` | `#pragma acc loop // { dg-warning "nested loop in reduction needs reduction clause for .sum." }`.
