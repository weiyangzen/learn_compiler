# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-add-3.c

## Purpose
- UBSan test case focused on `signed-integer-overflow` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros INT_MAX, INT_MIN.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s), an expected failing outcome.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 18 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow".
- `Harness signals`: 1 `dg-output` expectation(s), `dg-shouldfail` is set.
