# Research: sources/gcc/gcc/testsuite/gcc.dg/anon-struct-14.c

## Purpose
When using Plan 9 extensions, a typedef can conflict with an anonymous field. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `f`.

## Important APIs/Data Structures
Functions under test: int f(struct s2 *p). Type aliases: typedef struct { int a; } s1. Named structs/unions/enums referenced: struct s2.

## Control Flow
Defines 1 function(s): f. Observable branching/iteration constructs: return x1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fplan9-extensions" } */. Signal summary: warnings=0, errors=2, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
