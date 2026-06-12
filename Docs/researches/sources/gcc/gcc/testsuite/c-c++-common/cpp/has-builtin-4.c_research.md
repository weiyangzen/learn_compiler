# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-builtin-4.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. Top-of-file commentary says: { dg-do preprocess } The harness directives request do preprocess.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_builtin, __builtin_va_start, __builtin_va_end, __builtin_va_arg, __builtin_c23_va_start.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_builtin (__builtin_va_start) != 1, __has_builtin (__builtin_va_end) != 1, __has_builtin (__builtin_va_arg) != 1, (__STDC_VERSION__ >= 202311L || __cplusplus >= 202400L), plus 1 more. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
