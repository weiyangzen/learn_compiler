# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/floatn.c

## Purpose
Tests for _FloatN / _FloatNx types: test erroneous mixing with DFP.

## Important APIs/Data Structures
- Functions/helpers: f
- Decimal types under test: _Decimal32

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: none.
- Effective-target requirements: float32, float32x.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: none.
- Requires float32, float32x.
- Diagnostics encoded in source: 3 expected error annotation(s).
