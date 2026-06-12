# Research: sources/gcc/gcc/testsuite/gm2/extensions/run/pass/cvararg.c

## Purpose
Provides native support code for the GNU Modula-2 testcase `cvararg.c`. It exposes C or C++ symbols that the Modula-2 side imports to validate foreign function, exception, or runtime behavior.

## Important APIs/Data Structures
Defined functions: func, funcptr, funcptrint. Headers: <stdio.h>, <stdarg.h>, <stdlib.h>, <string.h>.

## Control Flow
The translation unit is helper-oriented: func, funcptr, funcptrint each perform one narrow operation and are invoked by external Fortran or Modula-2 drivers.

## Dependencies
The source depends on GNU Modula-2 harness code that imports or links it. Direct includes: <stdio.h>, <stdarg.h>, <stdlib.h>, <string.h>. Testsuite mode inferred from path: `run`.

## Integration Points
This native file integrates at the language boundary, supplying symbols or headers that GM2-generated code consumes during compile, link, or runtime exception tests.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior.

## Test/Build Signals
Testsuite mode inferred from path: `run`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
