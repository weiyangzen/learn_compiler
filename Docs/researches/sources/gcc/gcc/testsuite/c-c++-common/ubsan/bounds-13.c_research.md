# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-13.c

## Purpose
- UndefinedBehaviorSanitizer regression test for PR sanitizer/71498. It keeps the reproducer small while checking the sanitizer mode enabled by the file's DejaGnu options.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Types/data`: tagged types: S.
- `Low-level hooks`: attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls foo, bar.
- `Internal flow`: helper routines such as foo, bar encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -Wno-array-bounds", dg-options "-fsanitize=bounds -Wno-array-bounds -Wno-volatile" { target c++ }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 33 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -Wno-array-bounds", dg-options "-fsanitize=bounds -Wno-array-bounds -Wno-volatile" { target c++ }.
- `Harness signals`: 2 `dg-output` expectation(s).
