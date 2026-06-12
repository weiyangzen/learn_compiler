# Research: sources/gcc/gcc/testsuite/gcc.dg/anon-struct-13.c

## Purpose
Test for ambiguity when using the Plan 9 extensions. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 8 helper/test functions.

## Important APIs/Data Structures
Functions under test: char f1(struct B *p); void f2(struct A *p); void f3(struct B *p); char f4(struct E *p); void f6(struct C *p); void f7(struct E *p); .... Named structs/unions/enums referenced: struct A, struct B, struct C, struct D, struct E.

## Control Flow
Defines 8 function(s): f1, f2, f3, f4, f6, f7, f8, f9. Observable branching/iteration constructs: return x4.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fpermissive -fplan9-extensions" } */. Signal summary: warnings=2, errors=6, bogus-checks=0, messages=2, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
