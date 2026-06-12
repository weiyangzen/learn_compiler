# Research: sources/gcc/gcc/testsuite/gcc.dg/float-range-1.c

## Purpose
Checks that overflowing floating constants are diagnosed as warnings under pedantic compilation when infinities exist on the target.

## Important APIs/Data Structures
- Top-level functions: f

## Control Flow
There is no meaningful runtime path. The source declares overflowing or underflowing constants inside simple functions so front-end parsing emits the expected warnings or errors during compilation.

## Dependencies
- Primary dependency is the GCC front end and middle-end behavior selected by the embedded DejaGnu directives.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Diagnostic wording is part of the contract, so message text churn can break the test even when behavior is still acceptable.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-ansi -pedantic-errors -Woverflow" } */
- Diagnostic expectations: float a = 1e+100000000f; /* { dg-warning "floating constant exceeds range of 'float'" } */ double b = 1e+100000000; /* { dg-warning "floating constant exceeds range of 'double'" } */ long double c = 1e+100000000l; /* { dg-warning "floating constant exceeds range of 'long double'" } */
