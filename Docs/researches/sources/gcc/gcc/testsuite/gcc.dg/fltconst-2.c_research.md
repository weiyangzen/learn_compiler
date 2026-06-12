# Research: sources/gcc/gcc/testsuite/gcc.dg/fltconst-2.c

## Purpose
Verifies accepted GNU floating literal suffixes, including `d` forms, hex forms, and imaginary combinations.

## Important APIs/Data Structures
- No external library API is central; the test relies on small local functions, GCC builtins, and DejaGnu directives.

## Control Flow
The file uses minimal helper functions or declarations with compilation success as the primary signal, rather than complex runtime control flow.

## Dependencies
- Primary dependency is the GCC front end and middle-end behavior selected by the embedded DejaGnu directives.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- The main risk is overfitting to a narrow source spelling instead of the broader optimization intent being tested.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "-std=gnu99" } */
