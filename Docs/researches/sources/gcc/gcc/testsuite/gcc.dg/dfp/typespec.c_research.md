# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/typespec.c

## Purpose
Test for valid and invalid combinations of type specifiers.

## Important APIs/Data Structures
- Typedefs: type
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
No runtime path. The translation unit is a long catalog of invalid decimal type-specifier combinations; each declaration exists only to force a parser or semantic diagnostic at file scope.

## Dependencies
- DejaGnu mode: compile }.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Diagnostics encoded in source: 294 expected error annotation(s).
