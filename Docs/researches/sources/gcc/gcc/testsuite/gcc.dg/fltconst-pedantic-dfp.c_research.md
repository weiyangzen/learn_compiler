# Research: sources/gcc/gcc/testsuite/gcc.dg/fltconst-pedantic-dfp.c

## Purpose
Checks pedantic warnings for decimal floating suffixes and target-dependent rejection when decimal floating point is unsupported.

## Important APIs/Data Structures
- No external library API is central; the test relies on small local functions, GCC builtins, and DejaGnu directives.

## Control Flow
The file uses minimal helper functions or declarations with compilation success as the primary signal, rather than complex runtime control flow.

## Dependencies
- Primary dependency is the GCC front end and middle-end behavior selected by the embedded DejaGnu directives.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Diagnostic wording is part of the contract, so message text churn can break the test even when behavior is still acceptable.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-std=gnu17 -pedantic" } */
- Diagnostic expectations: double a = 1.dl;	/* { dg-warning "decimal float" } */ /* { dg-error "not supported for this target" "not supported" { target { ! dfp } } .-1 } */ double b = 1.df;	/* { dg-warning "decimal float" } */ /* { dg-error "not supported for this target" "not supported" { target { ! dfp } } .-1 } */ double c = 1.dd;	/* { dg-warning "decimal float" } */ /* { dg-error "not supported for this target" "not supported" { target { ! dfp } } .-1 } */
