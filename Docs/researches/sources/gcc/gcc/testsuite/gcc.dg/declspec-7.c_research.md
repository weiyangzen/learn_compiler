# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-7.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses typedef resolution, inline function debug attribution to keep the stimulus small while forcing the compiler to exercise the `declspec-7.c` scenario.

## Important APIs/Data Structures
- Typedef surface: f, w
- Function definitions: h
- Function declarations only: f0
- Top-level objects or constants: static static int a, b; extern extern int c, d; typedef typedef int e, f; extern typedef long z, w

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
- /* { dg-options "-fgnu89-inline" } */
- Expected diagnostics: 7 directive(s) annotate warnings/errors/bogus diagnostics inline.
