# Research: sources/gcc/gcc/testsuite/gcc.dg/floatn-errs.c

## Purpose
Checks that `_FloatN` types are treated as distinct types in declarations and old-style function definitions, producing the expected conflicts.

## Important APIs/Data Structures
- Top-level functions: f, g, h

## Control Flow
The file is intentionally ill-typed. It lays down pairs of declarations and old-style definitions that should collide, and the test passes only if the compiler emits the annotated conflict diagnostics.

## Dependencies
- DejaGnu target/config dependencies: /* { dg-add-options float32 } */ /* { dg-add-options float64 } */ /* { dg-add-options float32x } */ /* { dg-require-effective-target float32 } */ /* { dg-require-effective-target float32x } */ /* { dg-require-effective-target float64 } */

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Diagnostic wording is part of the contract, so message text churn can break the test even when behavior is still acceptable.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-std=gnu17" } */ /* { dg-add-options float32 } */ /* { dg-add-options float64 } */ /* { dg-add-options float32x } */
- Diagnostic expectations: extern float a; /* { dg-message "previous declaration" } */ extern _Float32 a; /* { dg-error "conflicting" } */ extern double b; /* { dg-message "previous declaration" } */ extern _Float32x b; /* { dg-error "conflicting" } */ extern _Float64 c; /* { dg-message "previous declaration" } */ extern _Float32x c; /* { dg-error "conflicting" } */ void g (double); /* { dg-error "prototype declaration" } */ _Float32 x; /* { dg-error "match prototype" } */ void h (_Float64); /* { dg-error "prototype declaration" } */ _Float32 x; /* { dg-error "match prototype" } */
