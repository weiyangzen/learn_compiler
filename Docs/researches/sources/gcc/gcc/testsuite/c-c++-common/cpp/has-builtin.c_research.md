# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-builtin.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) c/66970. Top-of-file commentary says: PR c/66970 - Add __has_builtin() macro Verify that errors are detected and handled gracefully. The harness directives request do compile, error "missing '\\\(' after '__has_builtin'", error "macro '__has_builtin' requires an identifier", error "macro '__has_builtin' requires an identifier", plus 11 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_builtin.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_builtin, __has_builtin             // { dg-error "missing '\\\(' after '__has_builtin'" }, __has_builtin (           // { dg-error "macro '__has_builtin' requires an identifier" }, __has_builtin ()          // { dg-error "macro '__has_builtin' requires an identifier" }, plus 11 more.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as missing '\\\(' after '__has_builtin', macro '__has_builtin' requires an identifier, expected '\\\)' after 'x', expected '\\\)' after 'p', plus 2 more are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile, error "missing '\\\(' after '__has_builtin'", error "macro '__has_builtin' requires an identifier", error "macro '__has_builtin' requires an identifier", error "macro '__has_builtin' requires an identifier", error "macro '__has_builtin' requires an identifier", plus 9 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include missing '\\\(' after '__has_builtin', macro '__has_builtin' requires an identifier, expected '\\\)' after 'x', expected '\\\)' after 'p', missing '\\\(', plus 1 more. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
