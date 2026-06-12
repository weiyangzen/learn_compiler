# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4d.c

## Purpose
- Thin wrapper that re-runs the multi-level stack-scrubbing scenario from `strub-run4.c` under the `at-calls` attribute variant of `strub-run4.c`, so the same runtime assertions are checked against a different strub configuration.

## Important APIs/data structures
- `Preprocessor role`: delegates into sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4.c rather than defining its own standalone runtime entry points.
- `Low-level hooks`: macros ATTR_STRUB_AT_CALLS, attributes __strub__ ("at-calls".

## Control flow
- No standalone control flow lives in this file; after preprocessing, `strub-run4.c` contributes leak_string, look_for_string, innermost, intermediate, internal, main.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/torture/strub-run4.c`, effective-target requirements `dg-require-effective-target strub`, compiler options `dg-options "-fstrub=strict"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 8 source line(s) in this file.
- `Options`: dg-options "-fstrub=strict".
- `Target requirements`: dg-require-effective-target strub.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
