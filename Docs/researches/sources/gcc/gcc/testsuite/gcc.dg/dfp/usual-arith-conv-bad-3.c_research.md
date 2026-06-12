# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/usual-arith-conv-bad-3.c

## Purpose
Test error for conditional expression between DFP and other

## Important APIs/Data Structures
- Functions/helpers: f
- Decimal types under test: _Decimal32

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
- Diagnostics encoded in source: 1 expected error annotation(s).
