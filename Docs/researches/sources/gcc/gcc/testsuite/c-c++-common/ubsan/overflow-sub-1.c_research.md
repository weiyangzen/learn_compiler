# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-sub-1.c

## Purpose
- Here, nothing should fail.

## Important APIs/data structures
- `Functions`: check, main.
- `Low-level hooks`: macros SCHAR_MAX, SCHAR_MIN, SHRT_MAX, SHRT_MIN, INT_MAX, INT_MIN, builtins __builtin_abort, attributes noinline,noclone.

## Control flow
- `main` drives the test and directly calls check.
- `Internal flow`: `check` contains explicit fail-fast checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow", dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow -Wno-volatile" { target c++ }`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 63 source line(s) in this file.
- `Options`: dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow", dg-options "-fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow -Wno-volatile" { target c++ }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
