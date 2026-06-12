# Research: sources/gcc/gcc/testsuite/gcc.dg/fltconst-double-pedantic-1.c

## Purpose
Checks that GNU double and imaginary literal suffixes are accepted but warned about in pedantic C99 mode.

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
- Options/feature gates: /* { dg-options "-std=c99 -pedantic" } */
- Diagnostic expectations: double a = 1.d;		/* { dg-warning "double constant" } */ double b = 1.D;		/* { dg-warning "double constant" } */ double c = 1.1e+2d;	/* { dg-warning "double constant" } */ double d = 1.di;	/* { dg-warning "imaginary constants" } */ double e = 1.dj;	/* { dg-warning "imaginary constants" } */ double f = 1.id;	/* { dg-warning "imaginary constants" } */ double g = 1.jd;	/* { dg-warning "imaginary constants" } */ double h = 0x1.5p1d;	/* { dg-warning "double constant" } */
