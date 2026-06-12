# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/vla-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `vla` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: main.
- Key types and data carriers: s.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 1 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=vla-bound -Wall -Wno-unused-variable -fno-sanitize-recover=vla-bound. The test contract is encoded inline in `vla-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 14 source lines, 1 dg-do markers, 1 dg-options markers, 1 function bodies.
