# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-6.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Copyright (C) 2003 Free Software Foundation. Verify that constant folding comparisons against built-in math functions don't cause any problems for the compiler, and produce expected results. Written by Roger Sayle, 15th March 2003.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `main`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
Source-level dependencies are `<float.h>`. DejaGnu drives it with option sets such as `-O2 -ffast-math`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `run` with options `-O2 -ffast-math`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
