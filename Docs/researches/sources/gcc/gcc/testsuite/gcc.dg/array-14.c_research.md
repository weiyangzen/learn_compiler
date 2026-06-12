# Research: sources/gcc/gcc/testsuite/gcc.dg/array-14.c

## Purpose
Verify that GCC forbids non-static initialization of flexible array members. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `foo`.

## Important APIs/Data Structures
Functions under test: void foo(). Type aliases: typedef char T[]. Named structs/unions/enums referenced: struct str. File-scope objects or static assertions: struct str a = { 2, "a" }.

## Control Flow
Defines 1 function(s): foo.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "" } */. Signal summary: warnings=0, errors=3, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
