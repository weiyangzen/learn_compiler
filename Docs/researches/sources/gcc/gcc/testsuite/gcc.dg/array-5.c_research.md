# Research: sources/gcc/gcc/testsuite/gcc.dg/array-5.c

## Purpose
Check compatibility of array declarations. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `func`.

## Important APIs/Data Structures
Functions under test: void func(int n, int m). File-scope objects or static assertions: char arr0[1]; char arr1[1]; char arr2[0]; char arr3[1]. External interfaces referenced: extern char arr0[]; extern char arr1[1]; extern char arr2[0]; extern char arr3[0].

## Control Flow
Defines 1 function(s): func.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-bogus, dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fpermissive" } */. Signal summary: warnings=1, errors=1, bogus-checks=1, messages=1, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
