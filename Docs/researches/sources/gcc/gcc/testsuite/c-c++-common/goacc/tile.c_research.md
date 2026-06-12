# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/tile.c

## Purpose
OpenACC testsuite file covering acc parallel. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel. Key clauses under test include tile, loop, vector, worker, gang.

## Important APIs/Data Structures
Top-level functions: `main()`, `par()`, `p3()`, `kern()`, `k3()`. Directive/API surface: `#pragma acc parallel`. Important clause/data-shape coverage: `tile`, `loop`, `vector`, `worker`, `gang`.

## Control Flow
The file is organized as 5 helper/test functions (`main`, `par`, `p3`, `kern`, `k3`), usually one per variant or regression scenario. Syntactic flow markers in the source include 105 `for` loop(s). The loops are shaped to stress tile parsing and canonical loop analysis, including malformed tiles and non-constant tile arguments in the negative cases.

## Dependencies
Direct includes: `#include <stdbool.h>`. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x33. Representative signals: `#pragma acc parallel loop tile (10, *, i) // { dg-error "" }` | `#pragma acc parallel loop tile // { dg-error "expected '\\\('" }` | `#pragma acc parallel loop tile () // { dg-error "" }` | `#pragma acc parallel loop tile (,1) // { dg-error "" }`.
