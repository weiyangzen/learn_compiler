# Research: sources/gcc/gcc/testsuite/gcc.dg/array-8.c

## Purpose
Test diagnostics for array references. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `g`.

## Important APIs/Data Structures
Functions under test: void g(void). Named structs/unions/enums referenced: struct s, enum e, struct si. File-scope objects or static assertions: _Bool b; char c; int *p; void *pv. External interfaces referenced: extern int a[].

## Control Flow
Defines 1 function(s): g.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-std=gnu89" } */. Signal summary: warnings=2, errors=7, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
