# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-4.c

## Purpose
Test invalid intra-routine parallelism. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc loop. Key clauses under test include gang, routine, worker, vector, seq, loop.

## Important APIs/Data Structures
Top-level functions: `seq()`. Directive/API surface: `#pragma acc routine`, `#pragma acc loop`. Important clause/data-shape coverage: `gang`, `routine`, `worker`, `vector`, `seq`, `loop`.

## Control Flow
Work is concentrated in `seq()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 16 `for` loop(s). Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: variant 'routine-4-extern.c', moving the callees 'extern'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x12, `dg-warning` x1, `dg-message` x3. Representative signals: `gang ();  /* { dg-error "routine call uses" }` | `worker ();  /* { dg-error "routine call uses" }` | `vector ();  /* { dg-error "routine call uses" }` | `#pragma acc loop // { dg-warning "insufficient partitioning" }`.
