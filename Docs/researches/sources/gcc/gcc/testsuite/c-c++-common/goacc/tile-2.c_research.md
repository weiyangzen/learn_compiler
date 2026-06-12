# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/tile-2.c

## Purpose
OpenACC testsuite file covering acc parallel, acc loop. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc loop. Key clauses under test include tile, loop.

## Important APIs/Data Structures
Top-level functions: `main()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc loop`. Important clause/data-shape coverage: `tile`, `loop`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 5 `for` loop(s). The loops are shaped to stress tile parsing and canonical loop analysis, including malformed tiles and non-constant tile arguments in the negative cases.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x2. Representative signals: `for (int ix = 0; ix < 30; ix++) /* { dg-error "not enough" }` | `for (int jx = 0; jx < ix; jx++) /* { dg-error "condition expression" }`.
