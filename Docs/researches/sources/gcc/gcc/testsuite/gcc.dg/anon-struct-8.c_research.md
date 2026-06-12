# Research: sources/gcc/gcc/testsuite/gcc.dg/anon-struct-8.c

## Purpose
Test diagnostics for structure member with no type specifier or declarator. Test with -pedantic-errors. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Named structs/unions/enums referenced: struct s.

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-pedantic-errors" } */. Signal summary: warnings=0, errors=1, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
