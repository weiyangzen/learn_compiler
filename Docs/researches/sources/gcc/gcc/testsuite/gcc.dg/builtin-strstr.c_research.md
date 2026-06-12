# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-strstr.c

## Purpose
Checks `strstr` builtin recognition and optimization so GCC can fold or inline searches without changing observable behavior. File banner: The strstr call is expanded to just "s", which should not result in a warning about discarding qualifiers in an assignment.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `foo`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. It uses default testsuite driver options unless target-specific directives override them.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `default options`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
