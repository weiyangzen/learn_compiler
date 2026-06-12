# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-negate-2.c

## Purpose
- UBSan test case focused on `signed-integer-overflow` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros SCHAR_MIN, SHRT_MIN, INT_MIN, LONG_MIN, LLONG_MIN, CHECK, builtins __builtin_abort.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 38 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
