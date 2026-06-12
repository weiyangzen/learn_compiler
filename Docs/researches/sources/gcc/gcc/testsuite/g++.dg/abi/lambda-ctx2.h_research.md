# Research: sources/gcc/gcc/testsuite/g++.dg/abi/lambda-ctx2.h

## Purpose
This file contributes GCC testsuite coverage for ABI layout, parameter passing, or mangling stability. It belongs to the `lambda-ctx` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `PR c++/107741`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: f, g.
- Declared routine surface: side_effect, x.
- Key types and data carriers: A, B, C, D, E.

## Control flow
Execution starts from f, g when the harness compiles, runs, or imports this file. Visible control constructs include 9 return.

## Dependencies
Forward or external APIs referenced in this file: side_effect, x.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/abi` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 43 source lines, 2 function bodies.
