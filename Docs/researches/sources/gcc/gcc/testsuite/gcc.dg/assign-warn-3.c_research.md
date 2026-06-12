# Research: sources/gcc/gcc/testsuite/gcc.dg/assign-warn-3.c

## Purpose
Test diagnostics for bad type conversion when inlining unprototyped functions: should not be errors with -pedantic-errors. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: void g0(unsigned char *x); void g1(unsigned int *x).

## Control Flow
Defines 2 function(s): g0, g1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-O3 -std=c99 -pedantic-errors" } */. Signal summary: warnings=0, errors=0, bogus-checks=2, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
