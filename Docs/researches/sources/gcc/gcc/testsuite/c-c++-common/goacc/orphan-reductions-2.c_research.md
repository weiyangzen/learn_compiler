# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/orphan-reductions-2.c

## Purpose
Verify that we diagnose "gang reduction on an orphan loop" for automatically It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc loop, acc parallel. Key clauses under test include gang, routine, reduction, vector, loop, worker, copy.

## Important APIs/Data Structures
Top-level functions: `f1()`, `f2()`, `f3()`, `main()`. Directive/API surface: `#pragma acc routine`, `#pragma acc loop`, `#pragma acc parallel`. Important clause/data-shape coverage: `gang`, `routine`, `reduction`, `vector`, `loop`, `worker`, `copy`.

## Control Flow
The file is organized as 4 helper/test functions (`f1`, `f2`, `f3`, `main`), usually one per variant or regression scenario. Syntactic flow markers in the source include 12 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-fopt-info-optimized-omp" }; { dg-additional-options "-Wopenacc-parallelism" }. Directive expectation mix: `dg-error` x3, `dg-optimized` x12, `dg-bogus` x1. Representative signals: `{ dg-do compile }` | `{ dg-additional-options "-fopt-info-optimized-omp" }` | `{ dg-additional-options "-Wopenacc-parallelism" }` | `{ dg-bogus "warning: region is worker partitioned but does not contain worker partitioned code" "TODO default 'gang' 'vector'" { xfail *-*-* } .+3 }`.
