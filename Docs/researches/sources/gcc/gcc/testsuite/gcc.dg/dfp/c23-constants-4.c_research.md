# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-constants-4.c

## Purpose
Test that DFP constants are accepted in C23 mode: compat warnings.

## Important APIs/Data Structures
- The file is intentionally minimal and relies on top-level declarations or expressions rather than reusable helpers.

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=c23 -Wc11-c23-compat.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=c23 -Wc11-c23-compat.
- Diagnostics encoded in source: 9 expected warning annotation(s).
