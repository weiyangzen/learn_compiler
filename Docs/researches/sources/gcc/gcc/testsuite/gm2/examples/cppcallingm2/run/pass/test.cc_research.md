# Research: sources/gcc/gcc/testsuite/gm2/examples/cppcallingm2/run/pass/test.cc

## Purpose
Provides native support code for the GNU Modula-2 testcase `test.cc`. It exposes C or C++ symbols that the Modula-2 side imports to validate foreign function, exception, or runtime behavior.

## Important APIs/Data Structures
Defined functions: dep, init, fini, construct_scaffold, deconstruct_scaffold, main. Macros/constants: USER_LIB. Headers: <stdio.h>, <m2/m2iso/m2rts.h>.

## Control Flow
Execution starts in `main`, which seeds test inputs, calls helper routines or foreign-language entry points, and relies on assertions, exit codes, or observable state changes to signal success.

## Dependencies
The source depends on GNU Modula-2 harness code that imports or links it. Direct includes: <stdio.h>, <m2/m2iso/m2rts.h>. Testsuite mode inferred from path: `run`.

## Integration Points
This native file integrates at the language boundary, supplying symbols or headers that GM2-generated code consumes during compile, link, or runtime exception tests.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior.

## Test/Build Signals
Testsuite mode inferred from path: `run`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
