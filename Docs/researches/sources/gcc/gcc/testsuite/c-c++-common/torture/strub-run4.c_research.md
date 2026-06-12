# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4.c

## Purpose
- Check that multi-level, multi-inlined functions still get cleaned up as expected, without overwriting temporary stack allocations while they should still be available.

## Important APIs/data structures
- `Functions`: leak_string, look_for_string, innermost, intermediate, internal, main.
- `Low-level hooks`: builtins __builtin_strcpy, __builtin_stack_address, __builtin_abort, __builtin_strcmp, __builtin_exit, attributes __always_inline__, __strub__, __strub__ ("internal", __strub__ ("disabled".

## Control flow
- `main` drives the test and directly calls look_for_string, internal.
- `Internal flow`: `look_for_string` contains explicit fail-fast checks; `innermost` -> leak_string; `intermediate` -> innermost; `internal` -> intermediate.

## Dependencies
- `Direct dependencies`: effective-target requirements `dg-require-effective-target strub`, compiler options `dg-options "-fstrub=all"`.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4c.c, sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4d.c, sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4i.c, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 107 source line(s) in this file.
- `Options`: dg-options "-fstrub=all".
- `Target requirements`: dg-require-effective-target strub.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
