# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-keywords-2.c

## Purpose
Test that _Decimal* keywords are accepted in C23 mode: compat warnings.

## Important APIs/Data Structures
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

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
- Diagnostics encoded in source: 3 expected warning annotation(s).
