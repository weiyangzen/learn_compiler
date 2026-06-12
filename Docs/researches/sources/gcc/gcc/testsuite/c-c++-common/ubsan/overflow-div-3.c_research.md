# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-div-3.c

## Purpose
- UBSan test case focused on `undefined` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo, handler, main.
- `Types/data`: tagged types: sigaction.
- `Low-level hooks`: attributes noipa.

## Control flow
- `main` drives the test and directly calls foo.
- `Internal flow`: `handler` -> foo.

## Dependencies
- `Direct dependencies`: system headers `limits.h, signal.h, stdlib.h`, compiler options `dg-options "-fsanitize=undefined -fno-sanitize-recover=signed-integer-overflow"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s), an expected failing outcome.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 42 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -fno-sanitize-recover=signed-integer-overflow".
- `Harness signals`: 2 `dg-output` expectation(s), `dg-shouldfail` is set.
