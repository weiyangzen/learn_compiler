# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-3.c

## Purpose
Test invalid calls to routines. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc loop, acc parallel. Key clauses under test include gang, routine, worker, vector, loop, seq, copy, reduction.

## Important APIs/Data Structures
Top-level functions: `seq()`, `main()`. Directive/API surface: `#pragma acc routine`, `#pragma acc loop`, `#pragma acc parallel`. Important clause/data-shape coverage: `gang`, `routine`, `worker`, `vector`, `loop`, `seq`, `copy`, `reduction`.

## Control Flow
The file is organized as 2 helper/test functions (`seq`, `main`), usually one per variant or regression scenario. Syntactic flow markers in the source include 18 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: variant 'routine-3-extern.c', moving the callees 'extern'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x6, `dg-warning` x1, `dg-message` x9. Representative signals: `gang () /* { dg-message "declared here" "3" }` | `worker () /* { dg-message "declared here" "2" }` | `vector () /* { dg-message "declared here" }` | `#pragma acc loop reduction (+:red) // { dg-warning "insufficient partitioning" }`.
