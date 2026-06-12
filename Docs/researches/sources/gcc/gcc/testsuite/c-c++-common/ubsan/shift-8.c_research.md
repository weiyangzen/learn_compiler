# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-8.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a compile unit rather than as production library code.

## Important APIs/data structures
- Defined routines: fn1, fn2, fn3, fn4, fn5, fn6, and 4 more.

## Control flow
Execution starts from fn1, fn2, fn3, fn4, fn5, fn6, and 4 more when the harness compiles, runs, or imports this file. Visible control constructs include 10 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: compile. Primary harness options: -fsanitize=undefined. Additional options: -std=gnu11" { target c, -std=c++11" { target c++. The test contract is encoded inline in `shift-8.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 64 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-additional-options markers, 10 function bodies.
