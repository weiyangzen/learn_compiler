# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-1.c

## Purpose
- Sanity-test -fsanitize=object-size. We use -fsanitize=undefined option to check that this feature doesn't clash with -fsanitize=bounds et al.

## Important APIs/data structures
- `Functions`: f1, f2, f3, f4, f5, main.
- `Low-level hooks`: macros N, builtins __builtin_calloc, __builtin_free, __builtin_memset, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls f1, f2, f3, f4, f5.
- `Internal flow`: helper routines such as f1, f2, f3, f4, f5 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 44 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 126 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: 44 `dg-output` expectation(s).
