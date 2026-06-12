# Research: sources/gcc/gcc/testsuite/g++.dg/compat/decimal/compat-common.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `compat-common` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `Several of the binary compatibility tests use these macros to allow debugging the test or tracking down a failure by getting an indication of whether each indiv`. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Declared routine surface: abort.
- Preprocessor fixtures: DEBUG_INIT, DEBUG_FPUTS, DEBUG_DOT, DEBUG_NL, DEBUG_FAIL, DEBUG_CHECK, and 4 more.

## Control flow
This file has no standalone entry point; control flow is injected by whichever neighboring testcase includes or compiles it. Visible control constructs include 1 if. The dominant control pattern is macro expansion that stamps out repeated init/check/test/testva call sequences to stress decimal argument passing and return-value compatibility.

## Dependencies
Direct includes: <stdio.h>, <complex.h>. Forward or external APIs referenced in this file: abort. Library/runtime calls visible in the source: abort.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat/decimal` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 55 source lines.
