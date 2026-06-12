# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-10.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses typedef resolution, inline function debug attribution to keep the stimulus small while forcing the compiler to exercise the `declspec-10.c` scenario.

## Important APIs/Data Structures
- Function definitions: f0, f1, f2, h, g, i, main
- Function declarations only: f3, f4, f5, f6, f7, f8
- Top-level objects or constants: auto int x; register int y; const void p1; extern void q

## Control Flow
The file defines 7 function(s). Control flow is still compact, with 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Exercises declaration attribute parsing in the C front end and checks how those attributes survive semantic analysis.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-pedantic" } */
- /* { dg-warning "file-scope declaration of 'y' specifies 'register'" "" { target *-*-* } .-1 } */
- /* { dg-message "error: register name not specified for 'y'" "not specified" { target *-*-* } .-2 } */
- Expected diagnostics: 22 directive(s) annotate warnings/errors/bogus diagnostics inline.
