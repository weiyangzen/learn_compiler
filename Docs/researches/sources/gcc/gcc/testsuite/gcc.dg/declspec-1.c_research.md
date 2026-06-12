# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-1.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses enum declarations, struct definitions and references, union layout or access, typedef resolution to keep the stimulus small while forcing the compiler to exercise the `declspec-1.c` scenario.

## Important APIs/Data Structures
- Named types: struct s0, union u0, enum e0, struct s1
- Typedef surface: t
- Top-level objects or constants: typedef int t; struct s0 int x0, x1; char union u0 x2, x3; enum e0 struct s1 x4, x5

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
- /* { dg-options "-std=gnu89" } */
- /* { dg-error "storage size of 'x0' isn't known" "" { target *-*-* } .-1 } */
- /* { dg-error "storage size of 'x4' isn't known" "" { target *-*-* } .-1 } */
- Expected diagnostics: 10 directive(s) annotate warnings/errors/bogus diagnostics inline.
