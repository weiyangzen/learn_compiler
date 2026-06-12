# Research: sources/gcc/gcc/testsuite/g++.dg/abi/arm_va_list2.h

## Purpose
This file contributes GCC testsuite coverage for ABI layout, parameter passing, or mangling stability. It belongs to the `arm_va_list` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `The mangling of va_list changed in GCC 4.4. We want to warn about that -- but not in a system header.`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: f.

## Control flow
Execution starts from f when the harness compiles, runs, or imports this file.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/abi` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 4 source lines, 1 function bodies.
