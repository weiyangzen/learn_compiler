# Research: sources/gcc/gcc/testsuite/g++.dg/compat/break/vbase11.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `vbase` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Declared routine surface: foo, bar.
- Key types and data carriers: base.

## Control flow
This file has no standalone entry point; control flow is injected by whichever neighboring testcase includes or compiles it.

## Dependencies
Forward or external APIs referenced in this file: foo, bar.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat/break` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 12 source lines.
