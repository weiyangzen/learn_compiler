# Research: sources/gcc/gcc/testsuite/g++.dg/compat/eh/ctor2.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `ctor` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: f, ~StreamBase, ~Stream.
- Declared routine surface: VBase, ~VBase, Stream, DerivedStream.
- Key types and data carriers: VBase, StreamBase.

## Control flow
Execution starts from f, ~StreamBase, ~Stream when the harness compiles, runs, or imports this file.

## Dependencies
Forward or external APIs referenced in this file: VBase, ~VBase, Stream, DerivedStream.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat/eh` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 22 source lines, 3 function bodies.
