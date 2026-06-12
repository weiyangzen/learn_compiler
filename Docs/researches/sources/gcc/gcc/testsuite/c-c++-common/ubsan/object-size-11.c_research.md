# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-11.c

## Purpose
- UndefinedBehaviorSanitizer regression test for PR sanitizer/81094. It keeps the reproducer small while checking the sanitizer mode enabled by the file's DejaGnu options.

## Important APIs/data structures
- `Functions`: f0, f1, main.
- `Types/data`: tagged types: S.
- `Low-level hooks`: macros N, builtins __builtin_calloc, __builtin_free, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls f1.
- `Internal flow`: `f1` -> f0.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=object-size"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 16 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 54 source line(s) in this file.
- `Options`: dg-options "-fsanitize=object-size".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: 16 `dg-output` expectation(s).
