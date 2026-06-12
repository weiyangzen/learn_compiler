# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-include-next-1.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. Top-of-file commentary says: { dg-do preprocess } The harness directives request do preprocess, error "used outside of preprocessing directive", error "used outside of preprocessing directive", error "used outside of preprocessing directive", plus 15 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_include_next. Declared test entrypoints include __has_include_next. Key macros defined locally are m1, m2, m3, m4, m5, H. Relevant pragma payloads include omp parallel if (__has_include_next ("<stdlib.h>")).

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_include_next ("stdlib.h"), __has_include_next (<stdlib.h>), !__has_include_next ("stdlib.h"), !__has_include_next (<stdlib.h>), plus 24 more. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch. Executable logic is concentrated in __has_include_next, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as used outside of preprocessing directive, missing, operator|missing, operator|missing\[^\n\r]*after, plus 2 more are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, error "used outside of preprocessing directive", error "used outside of preprocessing directive", error "used outside of preprocessing directive", error "used outside of preprocessing directive", error "missing", plus 13 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include used outside of preprocessing directive, missing, operator|missing, operator|missing\[^\n\r]*after, missing terminating, plus 1 more.
