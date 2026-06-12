# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-3-no.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses typedef resolution to keep the stimulus small while forcing the compiler to exercise the `declspec-3-no.c` scenario.

## Important APIs/Data Structures
- Typedef surface: x4, x5
- Function definitions: f
- Function declarations only: g, __attribute__
- Top-level objects or constants: static int x0; int static x1; extern int x2; int extern x3
- Attributes/keywords under test: __attribute__

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Exercises declaration attribute parsing in the C front end and checks how those attributes survive semantic analysis.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-Wextra -Wno-old-style-declaration" } */
- Expected diagnostics: 7 directive(s) annotate warnings/errors/bogus diagnostics inline.
