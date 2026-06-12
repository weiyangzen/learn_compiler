# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run1.c

## Purpose
- Check that a non-strub function leaves a string behind in the stack, and that equivalent strub functions don't. Avoid the use of red zones by avoiding leaf functions.

## Important APIs/data structures
- `Functions`: leak_string, look_for_string, callable, at_calls, internal, main.
- `Low-level hooks`: macros PAD, builtins __builtin_stack_address, __builtin_strcpy, __builtin_expect, __builtin_abort, __builtin_exit, attributes __always_inline__, __strub__ ("callable", __strub__ ("callable", __always_inline__, __noinline__, __noclone__, and 2 more.

## Control flow
- `main` drives the test and directly calls look_for_string, callable, at_calls, internal.
- `Internal flow`: `leak_string` -> callable; `look_for_string` contains explicit fail-fast checks; `callable` -> leak_string; `at_calls` -> leak_string; `internal` -> leak_string.

## Dependencies
- `Direct dependencies`: effective-target requirements `dg-require-effective-target strub`, compiler options `dg-options "-fstrub=strict"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 97 source line(s) in this file.
- `Options`: dg-options "-fstrub=strict".
- `Target requirements`: dg-require-effective-target strub.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
