# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-10.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a compile unit rather than as production library code. The top-of-file comments frame the case around `PR sanitizer/80067`.

## Important APIs/data structures
- Defined routines: foo.

## Control flow
Execution starts from foo when the harness compiles, runs, or imports this file.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: compile. Primary harness options: -fsanitize=shift. The test contract is encoded inline in `shift-10.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 10 source lines, 1 dg-do markers, 1 dg-options markers, 1 function bodies.
