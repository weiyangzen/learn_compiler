# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-align-6.c

## Purpose
Exercises C11 alignment syntax and semantics, including `_Alignas`, `_Alignof`, declarations, and conformance diagnostics. File banner: Test C11 _Alignof returning minimum alignment for a type. PR 52023.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `main`. Key macros: `CHECK_ALIGN`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `run` with options `-std=c11`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
