# Research: sources/gcc/gcc/testsuite/gm2/link/externalscaffold/pass/scaffold.c

## Purpose
Provides native support code for the GNU Modula-2 testcase `scaffold.c`. It exposes C or C++ symbols that the Modula-2 side imports to validate foreign function, exception, or runtime behavior.

## Important APIs/Data Structures
Defined functions: init, finish, main. Declared entry points: exit, m2pim_M2_SYSTEM_init, m2pim_M2_SYSTEM_fini, m2pim_M2_M2RTS_init, m2pim_M2_M2RTS_fini, m2pim_M2_RTExceptions_init, m2pim_M2_RTExceptions_fini, m2pim_M2RTS_Terminate, and 3 more.

## Control Flow
Execution starts in `main`, which seeds test inputs, calls helper routines or foreign-language entry points, and relies on assertions, exit codes, or observable state changes to signal success.

## Dependencies
The source depends on GNU Modula-2 harness code that imports or links it. Testsuite mode inferred from path: `pass`.

## Integration Points
This native file integrates at the language boundary, supplying symbols or headers that GM2-generated code consumes during compile, link, or runtime exception tests.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior.

## Test/Build Signals
Testsuite mode inferred from path: `pass`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
