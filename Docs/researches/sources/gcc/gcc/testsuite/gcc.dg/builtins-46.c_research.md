# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-46.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Copyright (C) 2004 Free Software Foundation. Check that rint, rintf, rintl, lrint, lrintf, lrintl, llrint, llrintf, llrintl, floor, floorf, floorl, ceil, ceilf, ceill, trunc, truncf, truncl, nearbyint, nearbyintf and nearbyintl built-in functions compile. Written by Uros Bizjak, 25th Aug 2004.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `test1`, `test11`, `test12`, `test2`, `test3`, `test4`, `test5`, `test1f`, `test11f`, `test12f`, and 11 more.

## Control Flow
Control flow is organized through helper routines such as `test1`, `test11`, `test12`, `test2`, `test3`, and 16 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -ffast-math`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -ffast-math`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
