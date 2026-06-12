# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/builtin-2.c

## Purpose
- UndefinedBehaviorSanitizer regression test for PR sanitizer/115127. It keeps the reproducer small while checking the sanitizer mode enabled by the file's DejaGnu options.

## Important APIs/data structures
- `Functions`: f1, f2, f3, f4, f5, f6, f7, f8.
- `Low-level hooks`: builtins __builtin_clz, __builtin_clzl, __builtin_clzll, __builtin_ctzl, __builtin_ctzll, __builtin_ctz, attributes noipa.

## Control flow
- `main` drives the test and directly calls f1, f2, f3, f4, f5, f6, f7, f8, and 2 more.
- `Internal flow`: helper routines such as f1, f2, f3, f4, f5, f6 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: system headers `stdio.h`, compiler options `dg-options "-fsanitize=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 5 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 90 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined".
- `Harness signals`: 5 `dg-output` expectation(s).
