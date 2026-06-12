# Research: sources/gcc/gcc/testsuite/gcc.dg/float-range-2.c

## Purpose
Checks that explicit infinity builtins are rejected on targets whose format does not support infinities.

## Important APIs/Data Structures
- Builtins: __builtin_inf, __builtin_inff, __builtin_infl
- Top-level functions: f

## Control Flow
There is no meaningful runtime path. The source declares overflowing or underflowing constants inside simple functions so front-end parsing emits the expected warnings or errors during compilation.

## Dependencies
- Primary dependency is the GCC front end and middle-end behavior selected by the embedded DejaGnu directives.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Diagnostic wording is part of the contract, so message text churn can break the test even when behavior is still acceptable.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Mode: /* { dg-do compile { target vax-*-* pdp11-*-* } } */
- Options/feature gates: /* { dg-options "-ansi -pedantic-errors" } */
- Diagnostic expectations: float a = __builtin_inff (); /* { dg-error "target format does not support infinity" } */ double b = __builtin_inf (); /* { dg-error "target format does not support infinity" } */ long double c = __builtin_infl (); /* { dg-error "target format does not support infinity" } */
