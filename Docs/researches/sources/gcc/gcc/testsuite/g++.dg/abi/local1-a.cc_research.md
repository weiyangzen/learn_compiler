# Research: sources/gcc/gcc/testsuite/g++.dg/abi/local1-a.cc

## Purpose
This file contributes GCC testsuite coverage for ABI layout, parameter passing, or mangling stability. It belongs to the `local1-a` testcase family and is exercised as a support-unit coverage unit rather than as production library code.

## Important APIs/data structures
- Defined routines: b, f, g.
- Declared routine surface: f.
- Key types and data carriers: B.

## Control flow
Execution starts from b, f, g when the harness compiles, runs, or imports this file. Visible control constructs include 2 return.

## Dependencies
Forward or external APIs referenced in this file: f.

## Integration points
The test contract is encoded inline in `local1-a.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 14 source lines, 3 function bodies.
