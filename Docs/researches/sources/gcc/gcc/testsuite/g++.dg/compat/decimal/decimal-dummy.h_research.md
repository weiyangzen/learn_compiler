# Research: sources/gcc/gcc/testsuite/g++.dg/compat/decimal/decimal-dummy.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `decimal-dummy` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: __val.
- Declared routine surface: __attribute__.
- Key types and data carriers: decimal32, decimal64, decimal128, __val.
- Attributes or standard attributes exercised: mode(SD, mode(DD, mode(TD.

## Control flow
Execution starts from __val when the harness compiles, runs, or imports this file. Visible control constructs include 6 return. The dominant control pattern is macro expansion that stamps out repeated init/check/test/testva call sequences to stress decimal argument passing and return-value compatibility.

## Dependencies
Forward or external APIs referenced in this file: __attribute__.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat/decimal` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 67 source lines, 1 function bodies.
