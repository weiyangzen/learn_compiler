# Research: sources/gcc/gcc/testsuite/g++.dg/compat/struct-layout-1_x2.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `struct-layout-1_x` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Preprocessor fixtures: F, N, B, TX.

## Control flow
This file has no standalone entry point; control flow is injected by whichever neighboring testcase includes or compiles it. Visible control constructs include 2 if.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 14 source lines.
