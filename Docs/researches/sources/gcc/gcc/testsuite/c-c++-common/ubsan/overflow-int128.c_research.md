# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-int128.c

## Purpose
- 2^127 - 1

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros INT128_MAX, INT128_MIN.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: effective-target requirements `dg-require-effective-target int128`, compiler options `dg-options "-fsanitize=signed-integer-overflow", dg-options "-fsanitize=signed-integer-overflow -Wno-volatile" { target c++ }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 10 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 49 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow", dg-options "-fsanitize=signed-integer-overflow -Wno-volatile" { target c++ }.
- `Target requirements`: dg-require-effective-target int128.
- `Harness signals`: 10 `dg-output` expectation(s).
