# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-1.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: main.
- Key types and data carriers: s, CULLI, VI.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 6 for, 1 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=shift -w. The test contract is encoded inline in `shift-1.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 31 source lines, 1 dg-do markers, 1 dg-options markers, 1 function bodies.
