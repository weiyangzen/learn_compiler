# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/wtr-conversion-1.c

## Purpose
Test for -Wtraditional warnings on conversions by prototypes.

## Important APIs/Data Structures
- Functions/helpers: testfunc1, foo_i, foo_d32, foo_d64, foo_d128, testfunc2
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -Wtraditional-conversion.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -Wtraditional-conversion.
- Diagnostics encoded in source: 15 expected warning annotation(s), 4 `dg-bogus` guard(s).
