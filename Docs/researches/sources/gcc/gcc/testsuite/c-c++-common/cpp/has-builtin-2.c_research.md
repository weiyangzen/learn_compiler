# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-builtin-2.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) c/66970. Top-of-file commentary says: PR c/66970 - Add __has_builtin() macro Verify __has_builtin evaluation for common built-ins and other identifiers. The harness directives request do compile.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_builtin, __builtin_abs, __builtin_isalpha, __builtin__Exit, __builtin_alloca, __builtin_is_constant_evaluated, __builtin_expect, __builtin_trap, plus 27 more.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as !__has_builtin (__builtin_abs), !__has_builtin (abs), __cplusplus, !__has_builtin (__builtin_isalpha), plus 53 more.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
