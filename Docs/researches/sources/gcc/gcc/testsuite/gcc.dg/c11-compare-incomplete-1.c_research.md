# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-compare-incomplete-1.c

## Purpose
Covers C11 rules for comparing incomplete types so the front end warns only in the standard-defined edge cases. File banner: Test comparisons of pointers to complete and incomplete types are accepted in C11 mode.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `f`, `f2`, `f3`, `f4`, `g`, `g2`, `g3`, `g4`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
