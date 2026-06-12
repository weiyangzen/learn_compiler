# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-14.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses struct definitions and references, typedef resolution to keep the stimulus small while forcing the compiler to exercise the `declspec-14.c` scenario.

## Important APIs/Data Structures
- Named types: struct foo, struct bar
- Function declarations only: typeof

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
- /* { dg-options "" } */
- Expected diagnostics: 2 directive(s) annotate warnings/errors/bogus diagnostics inline.
