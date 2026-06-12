# Research: sources/gcc/gcc/testsuite/gcc.dg/array-10.c

## Purpose
Test invalid array sizes at file scope: should not cause ICEs. Bugs 25161 and 27020. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Named structs/unions/enums referenced: struct b3, struct b4, struct c3, struct c4, struct d3, struct d4. File-scope objects or static assertions: int a; int b0[a]; int d0[1/0].

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "" } */ | /* { dg-warning "9:division by zero" "" { target *-*-* } .-1 } */ | /* { dg-warning "12:division by zero" "" { target *-*-* } .-1 } */ | /* { dg-warning "14:division by zero" "" { target *-*-* } .-1 } */ | /* { dg-warning "20:division by zero" "" { target *-*-* } .-1 } */ | /* { dg-warning "23:division by zero" "" { target *-*-* } .-1 } */. Signal summary: warnings=5, errors=18, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
