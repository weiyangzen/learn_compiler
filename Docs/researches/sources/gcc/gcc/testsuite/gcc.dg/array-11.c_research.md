# Research: sources/gcc/gcc/testsuite/gcc.dg/array-11.c

## Purpose
Verify that we can't do things to get ourselves in trouble with GCC's initialized flexible array member extension. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Type aliases: typedef int T[]. Named structs/unions/enums referenced: struct f, struct g, struct h. File-scope objects or static assertions: struct g g1 = { { 0, { } } }; struct g g2 = { { 0, { 1 } } }; struct h h1 = { { 0 }, 1 }.

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "" } */ | /* { dg-message "near init" "near" { target *-*-* } .-1 } */ | /* { dg-message "near init" "before end" { target *-*-* } .-1 } */. Signal summary: warnings=1, errors=1, bogus-checks=0, messages=2, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
