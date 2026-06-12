# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-2.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses a minimized declaration or code-generation scenario to keep the stimulus small while forcing the compiler to exercise the `declspec-2.c` scenario.

## Important APIs/Data Structures
- Top-level objects or constants: const const int x0, x1; long long x2, x3

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Exercises declaration attribute parsing in the C front end and checks how those attributes survive semantic analysis.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-std=gnu89 -pedantic" } */
- Expected diagnostics: 2 directive(s) annotate warnings/errors/bogus diagnostics inline.
