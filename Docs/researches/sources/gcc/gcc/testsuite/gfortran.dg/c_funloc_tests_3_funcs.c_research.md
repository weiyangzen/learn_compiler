# Research: sources/gcc/gcc/testsuite/gfortran.dg/c_funloc_tests_3_funcs.c

## Purpose
These functions support the test case c_funloc_tests_3.

## Important APIs/Data Structures
Defined functions: printIntC, returnFunc, callFunc. Declared entry points: printf. Headers: <stdlib.h>, <stdio.h>.

## Control Flow
The translation unit is helper-oriented: printIntC, returnFunc, callFunc each perform one narrow operation and are invoked by external Fortran or Modula-2 drivers.

## Dependencies
The source depends on DejaGnu directives and on a paired Fortran testcase for the full scenario. Direct includes: <stdlib.h>, <stdio.h>. Testsuite mode inferred from path: `compile`.

## Integration Points
Integration happens through the GCC testsuite harness: the file is compiled beside a Fortran peer, linked into one test executable or compile-only unit, and validated through dg directives, runtime exits, or diagnostic scans.

## Risks
Coverage is intentionally narrow and usually targets one regression or ABI edge, so unrelated frontend/runtime breakage can still go undetected.

## Test/Build Signals
Testsuite mode inferred from path: `compile`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
