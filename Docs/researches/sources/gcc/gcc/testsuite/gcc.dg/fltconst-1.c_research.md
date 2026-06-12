# Research: sources/gcc/gcc/testsuite/gcc.dg/fltconst-1.c

## Purpose
Verifies that malformed floating literal suffix combinations are rejected with precise column diagnostics.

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
- Options/feature gates: /* { dg-options "-std=gnu99 -fshow-column" } */
- Diagnostic expectations: double a = 1.ld;	/* { dg-error "12:invalid suffix" } */ double b = 1.fd;	/* { dg-error "12:invalid suffix" } */ double g = 1.ddd;	/* { dg-error "12:invalid suffix" } */ double h = 1.ldd;	/* { dg-error "12:invalid suffix" } */ double i = 1.dld;	/* { dg-error "12:invalid suffix" } */ double j = 1.ddl;	/* { dg-error "12:invalid suffix" } */ double k = 1.fdd;	/* { dg-error "12:invalid suffix" } */ double l = 1.dfd;	/* { dg-error "12:invalid suffix" } */ double m = 1.ddf;	/* { dg-error "12:invalid suffix" } */
