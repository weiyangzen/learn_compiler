# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-3-extern.c

## Purpose
Test invalid calls to routines. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc parallel, acc loop. Key clauses under test include gang, routine, worker, vector, seq, copy, reduction, loop.

## Important APIs/Data Structures
Top-level functions: `main()`. Directive/API surface: `#pragma acc routine`, `#pragma acc parallel`, `#pragma acc loop`. Important clause/data-shape coverage: `gang`, `routine`, `worker`, `vector`, `seq`, `copy`, `reduction`, `loop`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 15 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x6, `dg-warning` x1, `dg-message` x9. Representative signals: `extern int extern_gang (); /* { dg-message "declared here" "3" }` | `extern int extern_worker (); /* { dg-message "declared here" "2" }` | `extern int extern_vector (); /* { dg-message "declared here" }` | `#pragma acc loop reduction (+:red) // { dg-warning "insufficient partitioning" }`.
