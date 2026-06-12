# Research: sources/gcc/gcc/testsuite/gcc.dg/decl-9.c

## Purpose
This file is a GCC testsuite case for C declaration parsing and semantic analysis. It uses typedef resolution to keep the stimulus small while forcing the compiler to exercise the `decl-9.c` scenario.

## Important APIs/Data Structures
- Typedef surface: a
- Function definitions: f1, f2
- Top-level objects or constants: w *x; int z; y * z

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-std=gnu89 -pedantic-errors" } */
- /* { dg-error "mixed declarations" "" { target *-*-* } .-1 } */
- /* { dg-error "unknown type name 'd'" "unknown type name" { target *-*-* } .-1 } */
- Expected diagnostics: 12 directive(s) annotate warnings/errors/bogus diagnostics inline.
