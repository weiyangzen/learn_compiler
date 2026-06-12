# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/recovery-common.inc

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `recovery-common` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Defined routines: main.
- Key types and data carriers: s, CULLI, VI.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 1 return. The include is designed so multiple recovery tests can reuse the same sequence of undefined operations and then verify whether execution continues after each report.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/c-c++-common/ubsan` or by matching declarations expected by generated companion sources.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 19 source lines, 1 function bodies.
