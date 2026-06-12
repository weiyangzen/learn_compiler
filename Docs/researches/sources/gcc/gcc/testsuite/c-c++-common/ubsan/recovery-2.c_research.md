# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/recovery-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `recovery` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- The file is intentionally minimal and uses directives, declarations, and a small expression surface to trigger compiler behavior.

## Control flow
The testcase is mostly expression-driven and relies on top-level declarations or initializers rather than deep runtime control flow. Visible control constructs include 2 for.

## Dependencies
Direct includes: "recovery-common.inc".

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=undefined -fno-sanitize-recover=signed-integer-overflow -w. The test contract is encoded inline in `recovery-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 10 source lines, 1 dg-do markers, 1 dg-options markers.
