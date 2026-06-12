# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-invalid-2.c

## Purpose
PR c/69104. Test atomic routines for invalid memory model errors. This only needs to be tested on a single size. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: void load(atomic_int *i); void exchange(atomic_int *i); void clear(atomic_int *i).

## Control Flow
Defines 3 function(s): load, exchange, clear.

## Dependencies
Headers included: <stdatomic.h>.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* PR c/69104.  Test atomic routines for invalid memory model errors.  This | /* { dg-do compile } */ | /* { dg-require-effective-target sync_int_long } */. Signal summary: warnings=13, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=1, option-blocks=0, skip-rules=0.
