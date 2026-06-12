# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/object-size-3.c

## Purpose
- Test valid uses.

## Important APIs/data structures
- `Functions`: f1, f2, f3, main.
- `Low-level hooks`: macros N, builtins __builtin_calloc, __builtin_free, __builtin_memset, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls f1, f2, f3.
- `Internal flow`: helper routines such as f1, f2, f3 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=object-size -fno-sanitize-recover=object-size"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 57 source line(s) in this file.
- `Options`: dg-options "-fsanitize=object-size -fno-sanitize-recover=object-size".
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O2" }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
