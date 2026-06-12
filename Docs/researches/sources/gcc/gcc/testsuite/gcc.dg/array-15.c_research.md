# Research: sources/gcc/gcc/testsuite/gcc.dg/array-15.c

## Purpose
PR c/69262. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `fn1`.

## Important APIs/Data Structures
Functions under test: void fn1(int z[][]). Type aliases: typedef int T[]; typedef int U[][]. Named structs/unions/enums referenced: struct S, struct R, struct N. File-scope objects or static assertions: int x[][].

## Control Flow
Defines 1 function(s): fn1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus, dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* PR c/69262 */ | /* { dg-do compile } */ | /* { dg-options "-std=c11 -pedantic-errors" } */ | /* { dg-message "declaration of .a. as multidimensional array must have bounds" "" { target *-*-* } .-1 } */ | /* { dg-message "declaration of .a. as multidimensional array must have bounds" "" { target *-*-* } .-1 } */ | /* { dg-message "declaration of .U. as multidimensional array must have bounds" "" { target *-*-* } .-1 } */ | /* { dg-message "declaration of .x. as multidimensional array must have bounds" "" { target *-*-* } .-1 } */ | /* { dg-message "declaration of .z. as multidimensional array must have bounds" "" { target *-*-* } .-1 } */ | .... Signal summary: warnings=0, errors=12, bogus-checks=1, messages=11, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
