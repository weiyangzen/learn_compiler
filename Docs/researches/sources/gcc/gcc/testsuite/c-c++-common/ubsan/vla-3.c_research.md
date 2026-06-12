# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/vla-3.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `vla` testcase family and is exercised as a run unit rather than as production library code. The top-of-file comments frame the case around `Don't instrument the arrays here.`.

## Important APIs/data structures
- Defined routines: foo, main.

## Control flow
Execution starts from foo, main when the harness compiles, runs, or imports this file. Visible control constructs include 2 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=vla-bound -fno-sanitize-recover=vla-bound. The test contract is encoded inline in `vla-3.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 17 source lines, 1 dg-do markers, 1 dg-options markers, 2 function bodies.
