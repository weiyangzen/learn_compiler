# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stdc-rotate-4.c

## Purpose
Validates GCC's C11 `__builtin_stdc_rotate_left` and `__builtin_stdc_rotate_right` implementation, including typing, diagnostics, and execution semantics across integer widths. File banner: PR c/117456

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_abort`, `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`. Locally defined functions that encode the testcase: `f1`, `f2`, `f3`, `f4`, `_BitInt`, `main`. Important types or aggregates: `struct S`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_abort`, `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Conditional coverage depends on target integer-width support, so some subcases silently drop out on narrower configurations.

## Test/Build Signals
Harness mode is `run` with options `-std=c11`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
