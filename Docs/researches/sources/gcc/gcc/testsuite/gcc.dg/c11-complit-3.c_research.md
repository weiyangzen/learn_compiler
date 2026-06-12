# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-complit-3.c

## Purpose
Checks compound literal rules in C11 mode, including where the standard newly permits or still rejects particular forms. File banner: Test C23 storage class specifiers in compound literals not permitted for C11, but -Wno-c11-c23-compat disables the -pedantic diagnostic for that.

## Important APIs/Data Structures
The file is intentionally minimal; its important API surface is the declaration or expression form being compiled.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors -Wno-c11-c23-compat`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors -Wno-c11-c23-compat`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
