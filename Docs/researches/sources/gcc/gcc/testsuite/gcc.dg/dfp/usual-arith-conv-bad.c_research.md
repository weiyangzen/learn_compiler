# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/usual-arith-conv-bad.c

## Purpose
N1150 5.4: Usual arithmetic conversions.

## Important APIs/Data Structures
- Functions/helpers: foo
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Diagnostics encoded in source: 18 expected error annotation(s).
