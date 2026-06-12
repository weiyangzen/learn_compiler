# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/struct-component-kind-1.c

## Purpose
OpenACC testsuite file covering acc parallel, acc enter, acc update, acc exit. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc enter, acc update, acc exit. Key clauses under test include copy, copyin, copyout, present, enter, update, exit.

## Important APIs/Data Structures
Top-level functions: `main()`. Data structures under test: `struct s`. Preprocessor items used by the test: `N`. Directive/API surface: `#pragma acc parallel`, `#pragma acc enter`, `#pragma acc update`, `#pragma acc exit`. Important clause/data-shape coverage: `copy`, `copyin`, `copyout`, `present`, `enter`, `update`, `exit`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
Direct includes: `#include <stdlib.h>`. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: { dg-do compile }. Directive expectation mix: `dg-error` x7. Representative signals: `{ dg-do compile }` | `{ dg-error "data movement for component 'v\\.(s::)?base\\\[0\\\]' is not compatible with movement for struct 'v'" "" { target *-*-* } .-1 }` | `{ dg-error "data movement for component 'v\\.(s::)?base\\\[0\\\]' is not compatible with movement for struct 'v'" "" { target *-*-* } .-1 }` | `{ dg-error "data movement for component 'v\\.(s::)?base\\\[0\\\]' is not compatible with movement for struct 'v'" "" { target *-*-* } .-1 }`.
