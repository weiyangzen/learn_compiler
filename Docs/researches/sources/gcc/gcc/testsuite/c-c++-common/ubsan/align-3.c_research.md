# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-3.c

## Purpose
- UBSan test case focused on `undefined` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: f1, f2, f3, f4, f5, main.
- `Types/data`: tagged types: T, S, U.
- `Low-level hooks`: builtins __builtin_memcpy, __builtin_abort, __builtin_memset, attributes noinline, noclone, packed.

## Control flow
- `main` drives the test and directly calls f1, f2, f3, f4, f5.
- `Internal flow`: helper routines such as f1, f2, f3, f4, f5 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 67 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
