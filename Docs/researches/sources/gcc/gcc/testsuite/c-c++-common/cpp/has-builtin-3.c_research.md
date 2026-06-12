# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-builtin-3.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) c/66970. Top-of-file commentary says: PR c/66970 - Add __has_builtin() macro Verify __has_builtin evaluation for disabled library built-ins. The harness directives request do compile, options "-fno-builtin-abs", additional-options "-std=c90" { target c.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_builtin, __builtin_abs, __builtin_xxx, __builtin_vsnprintf.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as !__has_builtin (__builtin_abs), __has_builtin (abs), !__has_builtin (__builtin_vsnprintf), !__has_builtin (vsnprintf), plus 2 more.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile, options "-fno-builtin-abs", additional-options "-std=c90" { target c. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
