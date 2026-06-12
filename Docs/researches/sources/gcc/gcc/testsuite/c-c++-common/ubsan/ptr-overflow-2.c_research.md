# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/ptr-overflow-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `ptr-overflow` testcase family and is exercised as a run unit rather than as production library code. The top-of-file comments frame the case around `PR sanitizer/80998`.

## Important APIs/data structures
- Defined routines: f1, f2, f3, f4, f5, f6, and 6 more.
- Key types and data carriers: S.
- Attributes or standard attributes exercised: noinline, noclone.

## Control flow
Execution starts from f1, f2, f3, f4, f5, f6, and 6 more when the harness compiles, runs, or imports this file. Visible control constructs include 1 if, 27 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=pointer-overflow -fsanitize-recover=pointer-overflow -fno-ipa-icf -Wall. The test contract is encoded inline in `ptr-overflow-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 113 source lines, 1 dg-do markers, 1 dg-options markers, 12 function bodies.
