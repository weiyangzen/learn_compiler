# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-include-2.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) preprocessor/110558. Top-of-file commentary says: PR preprocessor/110558 { dg-do preprocess } Spaces surrounding the macro args previously caused a problem for __has_include(). The harness directives request do preprocess, bogus "__has_include".

## Important APIs/Data Structures
Primary builtins/operators under test are __has_include. Key macros defined locally are STRINGIZE, GET_INCLUDE.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_include(GET_INCLUDE(2)) && __has_include(GET_INCLUDE( 2)) && __has_include(GET_INCLUDE( 2 )). Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as __has_include are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, bogus "__has_include". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include __has_include. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
