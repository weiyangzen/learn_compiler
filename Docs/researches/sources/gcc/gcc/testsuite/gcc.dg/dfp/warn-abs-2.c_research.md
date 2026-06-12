# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/warn-abs-2.c

## Purpose
GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/dfp/warn-abs-2.c`.

## Important APIs/Data Structures
- Functions/helpers: test_size
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Builtins used: __builtin_fabsd32, __builtin_fabsd64, __builtin_fabsd128

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -Wabsolute-value.
- Includes: stdlib.h, complex.h, math.h.

## Integration Points
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -Wabsolute-value.
- Diagnostics encoded in source: 9 expected warning annotation(s).
