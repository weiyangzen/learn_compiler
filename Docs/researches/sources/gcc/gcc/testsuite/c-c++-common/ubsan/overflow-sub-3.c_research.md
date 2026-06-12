# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-sub-3.c

## Purpose
- UBSan test case focused on `signed-integer-overflow` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo1, foo2, main.
- `Low-level hooks`: builtins __builtin_abort, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls foo1, foo2.
- `Internal flow`: helper routines such as foo1, foo2 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=signed-integer-overflow"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 35 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow".
- `Harness signals`: 2 `dg-output` expectation(s).
