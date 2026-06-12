# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-21.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Copyright (C) 2003 Free Software Foundation. Verify that built-in math function constant folding doesn't cause any problems for the compiler. Written by Roger Sayle, 7th June 2003.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `test1`, `test2`, `test3`, `test1f`, `test2f`, `test3f`, `test1l`, `test2l`, `test3l`.

## Control Flow
Control flow is organized through helper routines such as `test1`, `test2`, `test3`, `test1f`, `test2f`, and 4 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -ffast-math`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -ffast-math`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
