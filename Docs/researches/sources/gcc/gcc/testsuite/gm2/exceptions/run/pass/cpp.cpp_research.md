# Research: sources/gcc/gcc/testsuite/gm2/exceptions/run/pass/cpp.cpp

## Purpose
Provides native support code for the GNU Modula-2 testcase `cpp.cpp`. It exposes C or C++ symbols that the Modula-2 side imports to validate foreign function, exception, or runtime behavior.

## Important APIs/Data Structures
Headers: <stdio.h>, <stdlib.h>.

## Control Flow
Control flow is minimal; the file mainly provides declarations or compile-time structure for another translation unit.

## Dependencies
The source depends on GNU Modula-2 harness code that imports or links it. Direct includes: <stdio.h>, <stdlib.h>. Testsuite mode inferred from path: `run`.

## Integration Points
This native file integrates at the language boundary, supplying symbols or headers that GM2-generated code consumes during compile, link, or runtime exception tests.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior.

## Test/Build Signals
Testsuite mode inferred from path: `run`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
