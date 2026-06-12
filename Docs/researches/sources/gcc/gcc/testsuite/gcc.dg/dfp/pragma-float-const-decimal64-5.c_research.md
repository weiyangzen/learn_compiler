# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/pragma-float-const-decimal64-5.c

## Purpose
N1312 7.1.1: The FLOAT_CONST_DECIMAL64 pragma.

## Important APIs/Data Structures
- Functions/helpers: _Pragma
- Pragmas/directives exercised: #pragma STDC FLOAT_CONST_DECIMAL64 ON		/* { dg-warning "ISO C" } */, #pragma STDC FLOAT_CONST_DECIMAL64 OFF		/* { dg-warning "ISO C" } */, #pragma STDC FLOAT_CONST_DECIMAL64 DEFAULT	/* { dg-warning "ISO C" } */

## Control Flow
No runtime path. The file arranges declarations, expressions, and pragma placements specifically to force front-end acceptance, warnings, or errors, and the DejaGnu annotations verify those diagnostics and their locations.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=c99 -pedantic.

## Integration Points
- Covers the parser and pragma-state machinery behind `#pragma STDC FLOAT_CONST_DECIMAL64`, including `_Pragma` handling and state scoping.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=c99 -pedantic.
- Diagnostics encoded in source: 6 expected warning annotation(s).
