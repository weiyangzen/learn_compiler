# Research: sources/gcc/gcc/testsuite/gcc.dg/decl-1.c

## Purpose
This file is a GCC testsuite case for C declaration parsing and semantic analysis. It uses typedef resolution, pointer or function-pointer types to keep the stimulus small while forcing the compiler to exercise the `decl-1.c` scenario.

## Important APIs/Data Structures
- Typedef surface: x, y
- Function definitions: main
- Function declarations only: proc, proc2, proc3
- Top-level objects or constants: typedef int x; typedef int y

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- Expected diagnostics: 2 directive(s) annotate warnings/errors/bogus diagnostics inline.
