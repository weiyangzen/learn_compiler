# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-9.c

## Purpose
- UndefinedBehaviorSanitizer regression test for PR sanitizer/65280. It keeps the reproducer small while checking the sanitizer mode enabled by the file's DejaGnu options.

## Important APIs/data structures
- `Functions`: int, main.

## Control flow
- `main` drives the test and directly calls int.
- `Internal flow`: helper routines such as int encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 25 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds".
- `Harness signals`: 2 `dg-output` expectation(s).
