# Research: sources/gcc/gcc/testsuite/g++.dg/compat/decimal/return_y.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `return_y` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Declared routine surface: va_start, va_end.
- Preprocessor fixtures: T.

## Control flow
This file has no standalone entry point; control flow is injected by whichever neighboring testcase includes or compiles it. Visible control constructs include 1 for, 3 return. The dominant control pattern is macro expansion that stamps out repeated init/check/test/testva call sequences to stress decimal argument passing and return-value compatibility.

## Dependencies
Direct includes: <stdarg.h>, "compat-common.h". Forward or external APIs referenced in this file: va_start, va_end.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat/decimal` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 67 source lines.
