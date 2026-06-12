# Research: sources/gcc/gcc/testsuite/gcc.dg/deprecated-2.c

## Purpose
This file is a GCC testsuite case for deprecated attribute diagnostics. It uses struct definitions and references, deprecation diagnostics to keep the stimulus small while forcing the compiler to exercise the `deprecated-2.c` scenario.

## Important APIs/Data Structures
- Attributes/keywords under test: __attribute__

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integrates with the diagnostic subsystem through expected warning text rather than code generation alone.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "" } */
- Expected diagnostics: 2 directive(s) annotate warnings/errors/bogus diagnostics inline.
