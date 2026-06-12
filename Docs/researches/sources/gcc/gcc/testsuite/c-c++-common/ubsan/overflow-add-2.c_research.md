# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-add-2.c

## Purpose
- UBSan test case focused on `signed-integer-overflow` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros INT_MAX, INT_MIN, LONG_MAX, LONG_MIN, LLONG_MAX, LLONG_MIN.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable", dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -Wno-volatile" { target c++ }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 14 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 62 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable", dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -Wno-volatile" { target c++ }.
- `Harness signals`: 14 `dg-output` expectation(s).
