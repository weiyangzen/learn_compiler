# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/orphan-reductions-1.c

## Purpose
Test orphan reductions. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc loop. Key clauses under test include seq, routine, reduction, loop, gang, worker, vector.

## Important APIs/Data Structures
Top-level functions: `seq_reduction()`, `gang_reduction()`, `worker_reduction()`, `vector_reduction()`. Directive/API surface: `#pragma acc routine`, `#pragma acc loop`. Important clause/data-shape coverage: `seq`, `routine`, `reduction`, `loop`, `gang`, `worker`, `vector`.

## Control Flow
The file is organized as 4 helper/test functions (`seq_reduction`, `gang_reduction`, `worker_reduction`, `vector_reduction`), usually one per variant or regression scenario. Syntactic flow markers in the source include 5 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: { dg-do compile }. Directive expectation mix: `dg-error` x2. Representative signals: `{ dg-do compile }` | `#pragma acc loop gang reduction(+:s1) /* { dg-error "gang reduction on an orphan loop" }` | `#pragma acc loop gang reduction(+:s2) /* { dg-error "gang reduction on an orphan loop" }`.
