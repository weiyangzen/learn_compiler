# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-18.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses struct definitions and references, typedef resolution, pointer or function-pointer types, array typing or indexing to keep the stimulus small while forcing the compiler to exercise the `declspec-18.c` scenario.

## Important APIs/Data Structures
- Named types: struct s
- Typedef surface: z
- Function definitions: f5, f6
- Function declarations only: p1, p2, p3, p4, p5, p6, p7, p8
- Top-level objects or constants: static t1 *a; int z; typedef t2 *z; int recover1

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 5 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Exercises declaration attribute parsing in the C front end and checks how those attributes survive semantic analysis.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-std=gnu89" } */
- /* { dg-error "'z' redeclared " "redeclared" { target *-*-* } .-1 } */
- /* { dg-error "undeclared" "undeclared" { target *-*-* } .-1 } */
- Expected diagnostics: 46 directive(s) annotate warnings/errors/bogus diagnostics inline.
