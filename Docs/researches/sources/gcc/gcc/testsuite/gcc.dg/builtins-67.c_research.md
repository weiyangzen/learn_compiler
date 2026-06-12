# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-67.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Check that conversion functions link correctly with -ffast-math.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `ifloor`, `ifloorf`, `ifloorl`, `lfloor`, `lfloorf`, `lfloorl`, `llfloor`, `llfloorf`, `llfloorl`, `iceil`, and 15 more.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. The `dg-do link` mode means success depends on compile-time folding and symbol resolution being strong enough that the final link matches the test's expectations.

## Dependencies
Source-level dependencies are `"builtins-config.h"`. DejaGnu drives it with option sets such as `-ffast-math -lm`. `builtins-config.h` gates expectations on target runtime availability, so this testcase depends on target macros matching GCC's builtin enablement assumptions.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Runtime-library feature mismatches can produce target-specific false failures unless the config header stays aligned with backend capability macros.

## Test/Build Signals
Harness mode is `link` with options `-ffast-math -lm`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
