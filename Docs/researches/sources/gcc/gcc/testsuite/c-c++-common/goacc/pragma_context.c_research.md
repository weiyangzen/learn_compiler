# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/pragma_context.c

## Purpose
pragma_external It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc update. Key clauses under test include update.

## Important APIs/Data Structures
Top-level functions: `f2()`, `f3()`. Data structures under test: `struct s_pragma_struct`. Directive/API surface: `#pragma acc update`. Important clause/data-shape coverage: `update`.

## Control Flow
The file is organized as 2 helper/test functions (`f2`, `f3`), usually one per variant or regression scenario. Syntactic flow markers in the source include 1 conditional site(s). The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Skips/target filters: { dg-skip-if "not yet" { c++ } }. Directive expectation mix: `dg-error` x4. Representative signals: `{ dg-skip-if "not yet" { c++ } }` | `#pragma acc update /* { dg-error "expected declaration specifiers before '#pragma'" }` | `#pragma acc update /* { dg-error "expected declaration specifiers before '#pragma'" }` | `#pragma acc update /* { dg-error "expected declaration specifiers before '#pragma'" }`.
