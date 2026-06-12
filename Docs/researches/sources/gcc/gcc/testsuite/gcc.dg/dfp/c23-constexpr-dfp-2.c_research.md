# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-constexpr-dfp-2.c

## Purpose
Test C23 constexpr.  Invalid code, compilation tests, DFP. Test conversions between binary and decimal.

## Important APIs/Data Structures
- Functions/helpers: f0
- Decimal types under test: _Decimal128, _Decimal32, _Decimal64
- Builtins used: __builtin_infd32, __builtin_nand32, __builtin_nansd64, __builtin_nansd128, __builtin_nansd32

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=c23 -pedantic-errors.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=c23 -pedantic-errors.
- Diagnostics encoded in source: 34 expected error annotation(s).
