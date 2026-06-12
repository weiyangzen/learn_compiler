# Research: sources/gcc/gcc/testsuite/gcc.dg/decl-8.c

## Purpose
This file is a GCC testsuite case for C declaration parsing and semantic analysis. It uses typedef resolution to keep the stimulus small while forcing the compiler to exercise the `decl-8.c` scenario.

## Important APIs/Data Structures
- Typedef surface: I, I1
- Top-level objects or constants: typedef int I; typedef int I1; typedef long I1

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-std=gnu89 -pedantic-errors" } */
- Expected diagnostics: 4 directive(s) annotate warnings/errors/bogus diagnostics inline.
