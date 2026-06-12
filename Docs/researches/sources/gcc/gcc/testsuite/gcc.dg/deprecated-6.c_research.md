# Research: sources/gcc/gcc/testsuite/gcc.dg/deprecated-6.c

## Purpose
This file is a GCC testsuite case for deprecated attribute diagnostics. It uses deprecation diagnostics to keep the stimulus small while forcing the compiler to exercise the `deprecated-6.c` scenario.

## Important APIs/Data Structures
- Function definitions: f
- Function declarations only: func
- Attributes/keywords under test: __attribute__

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integrates with the diagnostic subsystem through expected warning text rather than code generation alone.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "" } */
- Expected diagnostics: 1 directive(s) annotate warnings/errors/bogus diagnostics inline.
