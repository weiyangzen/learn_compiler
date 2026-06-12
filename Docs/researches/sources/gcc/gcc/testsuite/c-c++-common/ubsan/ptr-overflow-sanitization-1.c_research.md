# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/ptr-overflow-sanitization-1.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `ptr-overflow-sanitization` testcase family and is exercised as a support-unit coverage unit rather than as production library code.

## Important APIs/data structures
- Defined routines: foo, bar, baz, positive_and_positive, negative_to_positive, negative_to_negative.
- Preprocessor fixtures: SMAX.

## Control flow
Execution starts from foo, bar, baz, positive_and_positive, negative_to_positive, negative_to_negative when the harness compiles, runs, or imports this file. Visible control constructs include 1 if.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
Primary harness options: -O -fsanitize=pointer-overflow -fdump-tree-optimized. Skip gates: { *-*-*. The file uses 1 `dg-final` checks to integrate with dump scanning or post-run output validation. The test contract is encoded inline in `ptr-overflow-sanitization-1.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 78 source lines, 1 dg-options markers, 1 dg-skip-if markers, 1 dg-final markers, 6 function bodies.
