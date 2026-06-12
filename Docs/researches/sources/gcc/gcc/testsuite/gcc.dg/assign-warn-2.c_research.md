# Research: sources/gcc/gcc/testsuite/gcc.dg/assign-warn-2.c

## Purpose
Test diagnostics for bad implicit type conversions. -pedantic-errors test. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Type aliases: typedef void (*nrfp)(void) __attribute__((noreturn)). Named structs/unions/enums referenced: struct s.

## Control Flow
Observable branching/iteration constructs: return x1.

## Dependencies
Compiler-specific dependencies: GNU attributes.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-pedantic-errors -ftrack-macro-expansion=0" } */ | /* { dg-message "note: expected '\[^'\n\]*' but argument is of type '\[^'\n\]*'" "note: expected" { target *-*-* } 0 } */. Signal summary: warnings=0, errors=80, bogus-checks=0, messages=1, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
