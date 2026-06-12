# Research: sources/gcc/gcc/testsuite/gcc.dg/array-quals-2.c

## Purpose
Test that pointers to arrays of differently qualified types aren't permitted in conditional expressions, and that qualifiers aren't lost in forming composite types. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: void *f(void); T *g(void). Type aliases: typedef const char T[1]; typedef const char T2[1]; typedef volatile char U[1]. File-scope objects or static assertions: T *p; T2 *p2; U *q.

## Control Flow
Defines 2 function(s): f, g. Observable branching/iteration constructs: return x2.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-std=gnu17 -pedantic -Wno-discarded-array-qualifiers" } */. Signal summary: warnings=1, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
