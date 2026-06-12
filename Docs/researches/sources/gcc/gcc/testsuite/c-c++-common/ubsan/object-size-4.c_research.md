# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-4.c

## Purpose
- Test that we instrument flexible array members.

## Important APIs/data structures
- `Functions`: main.
- `Types/data`: tagged types: T, U.
- `Low-level hooks`: builtins __builtin_calloc.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=object-size"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 8 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 32 source line(s) in this file.
- `Options`: dg-options "-fsanitize=object-size".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: 8 `dg-output` expectation(s).
