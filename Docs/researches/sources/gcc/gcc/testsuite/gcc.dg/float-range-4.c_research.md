# Research: sources/gcc/gcc/testsuite/gcc.dg/float-range-4.c

## Purpose
Confirms the same constant range cases as `float-range-3.c`, but with overflow warnings disabled so successful compilation is the signal.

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
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-Wno-overflow -std=c99" } */
