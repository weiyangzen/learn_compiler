# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-64.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin___clear_cache`, `__builtin_alloca`. Locally defined functions that encode the testcase: `main`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. It uses default testsuite driver options unless target-specific directives override them.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin___clear_cache`, `__builtin_alloca`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `run` with options `default options`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
