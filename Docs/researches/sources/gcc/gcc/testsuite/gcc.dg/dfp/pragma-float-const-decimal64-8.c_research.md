# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/pragma-float-const-decimal64-8.c

## Purpose
N1312 7.1.1: The FLOAT_CONST_DECIMAL64 pragma.

## Important APIs/Data Structures
- Functions/helpers: f1, f2, f3, f4, f5, f6, f8, f9, foo9, f10, and 3 more
- Macros: MAX
- Data structures: struct S1, struct S2, struct S3, enum E1, enum E2, enum E3, struct A, struct
- Pragmas/directives exercised: #pragma STDC FLOAT_CONST_DECIMAL64 OFF, #pragma STDC FLOAT_CONST_DECIMAL64 ON, #pragma STDC FLOAT_CONST_DECIMAL64 ON	/* { dg-warning "invalid location" } */, #pragma STDC FLOAT_CONST_DECIMAL64 ON	/* { dg-error "#pragma" } */, #pragma STDC FLOAT_CONST_DECIMAL64 OFF	/* { dg-error "#pragma" } */, and 2 more

## Control Flow
No runtime path. The file arranges declarations, expressions, and pragma placements specifically to force front-end acceptance, warnings, or errors, and the DejaGnu annotations verify those diagnostics and their locations.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -Wall.

## Integration Points
- Covers the parser and pragma-state machinery behind `#pragma STDC FLOAT_CONST_DECIMAL64`, including `_Pragma` handling and state scoping.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -Wall.
- Diagnostics encoded in source: 7 expected error annotation(s), 13 expected warning annotation(s).
