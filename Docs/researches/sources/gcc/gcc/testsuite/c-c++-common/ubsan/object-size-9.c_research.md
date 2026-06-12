# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-9.c

## Purpose
- Test PARM_DECLs and RESULT_DECLs.

## Important APIs/data structures
- `Functions`: f1, f2, f3, f4, f5, main.
- `Types/data`: tagged types: T, C, U, S.
- `Low-level hooks`: builtins __builtin_memcpy, __builtin_exit, attributes aligned(4096.

## Control flow
- `main` drives the test and directly calls f1, f2, f3, f4, f5.
- `Internal flow`: helper routines such as f1, f2, f3, f4, f5 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-Wno-stringop-overflow -fsanitize=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 22 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 102 source line(s) in this file.
- `Options`: dg-options "-Wno-stringop-overflow -fsanitize=undefined".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: 22 `dg-output` expectation(s).
