# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/reduction-promotions.c

## Purpose
Integer reductions. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc serial. Key clauses under test include reduction, copy, pcopy, present, copyin, pcopyin, copyout, pcopyout.

## Important APIs/Data Structures
Top-level functions: `main()`. Preprocessor items used by the test: `n`. Directive/API surface: `#pragma acc parallel`, `#pragma acc serial`. Important clause/data-shape coverage: `reduction`, `copy`, `pcopy`, `present`, `copyin`, `pcopyin`, `copyout`, `pcopyout`, `pcreate`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-warning` x12. Representative signals: `#pragma acc parallel reduction(+:v1,v2) copyin(v1,v2) /* { dg-warning "incompatible data clause with reduction" }` | `#pragma acc parallel reduction(+:v1,v2) pcopyin(v1,v2) /* { dg-warning "incompatible data clause with reduction" }` | `#pragma acc parallel reduction(+:v1,v2) copyout(v1,v2) /* { dg-warning "incompatible data clause with reduction" }` | `#pragma acc parallel reduction(+:v1,v2) pcopyout(v1,v2) /* { dg-warning "incompatible data clause with reduction" }`.
