# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/sanitize-recover-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `sanitize-recover` testcase family and is exercised as a compile unit rather than as production library code.

## Important APIs/data structures
- The file is intentionally minimal and uses directives, declarations, and a small expression surface to trigger compiler behavior.

## Control flow
The testcase is mostly expression-driven and relies on top-level declarations or initializers rather than deep runtime control flow. Visible control constructs include 2 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: compile. Primary harness options: -fsanitize-recover=return. The test contract is encoded inline in `sanitize-recover-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 6 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-error markers.
