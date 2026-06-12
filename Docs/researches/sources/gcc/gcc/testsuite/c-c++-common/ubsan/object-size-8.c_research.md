# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-8.c

## Purpose
- OK

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Types/data`: tagged types: S.
- `Low-level hooks`: builtins __builtin_calloc, attributes always_inline.

## Control flow
- `main` drives the test and directly calls bar.
- `Internal flow`: `bar` -> foo.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 4 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 33 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: 4 `dg-output` expectation(s).
