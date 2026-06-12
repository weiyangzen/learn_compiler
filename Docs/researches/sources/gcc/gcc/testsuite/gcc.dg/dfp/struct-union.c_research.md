# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/struct-union.c

## Purpose
C99 6.5.2.3 Structure and union members.

## Important APIs/Data Structures
- Functions/helpers: g, h
- Data structures: struct s, struct sv, union u
- Decimal types under test: _Decimal32, _Decimal64

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -O -Wall.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -O -Wall.
- Diagnostics encoded in source: 12 expected error annotation(s).
