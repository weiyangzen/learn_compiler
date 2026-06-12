# Research: sources/gcc/gcc/testsuite/gcc.dg/float-range-5.c

## Purpose
Confirms pedantic-errors mode still emits range and truncation warnings, not hard errors, for floating constant overflow and underflow.

## Important APIs/Data Structures
- Headers: #include <math.h>
- Macros/data definitions: INFINITY (__builtin_inff ())
- Builtins: __builtin_inff

## Control Flow
There is no meaningful runtime path. The source declares overflowing or underflowing constants inside simple functions so front-end parsing emits the expected warnings or errors during compilation.

## Dependencies
- C headers directly included by the test: #include <math.h>.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Diagnostic wording is part of the contract, so message text churn can break the test even when behavior is still acceptable.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-pedantic-errors -std=c99" } */
- Diagnostic expectations: float f1 = 3.5E+38f;  /* { dg-warning "floating constant exceeds range" } */ float f2 = -3.5E+38f; /* { dg-warning "floating constant exceeds range" } */ double d1 = 1.9E+308;  /* { dg-warning "floating constant exceeds range" } */ double d2 = -1.9E+308; /* { dg-warning "floating constant exceeds range" } */ float f11 = 3.3E-10000000000000000000f;  /* { dg-warning "floating constant truncated to zero" } */ float f22 = -3.3E-10000000000000000000f; /* { dg-warning "floating constant truncated to zero" } */ float f1 = 3.3E-46f;  /* { dg-warning "floating constant truncated to zero" } */ float f2 = -3.3E-46f; /* { dg-warning "floating constant truncated to zero" } */ double d11 = 3.3E-10000000000000000000;  /* { dg-warning "floating constant truncated to zero" } */ double d22 = -3.3E-10000000000000000000; /* { dg-warning "floating constant truncated to zero" } */ ...
