# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-18.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do preprocess } { dg-options "" } { dg-error "expected parameter name" "" { target *-*-* } .-1 } { dg-error "expected parameter name" "" { target *-*-* } .-1 } { dg-error "expected parameter name" "" { target *-*-*  The harness directives request do preprocess, options "", error "duplicate embed parameter 'gnu::base64'", error "expected '\\\('", plus 40 more.

## Important APIs/Data Structures
Primary builtins/operators under test are #embed, __has_embed.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as 1 + __has_embed ("." gnu::base64("") __gnu__::__base64__("")) /* { dg-error "duplicate embed parameter 'gnu::base64'" } */, 1 + __has_embed (__FILE__ __gnu__::__base64__ prefix() suffix()) /* { dg-error "expected '\\\('" } */, 1 + __has_embed (__FILE__ __gnu__::__base64__(1) prefix() suffix()) /* { dg-error "expected character string literal" } */, 1 + __has_embed (__FILE__ gnu::base64() prefix() suffix()) /* { dg-error "expected character string literal" } */, plus 8 more.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as duplicate embed parameter 'gnu::base64', expected '\\\(', expected character string literal, expected parameter name, plus 5 more are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, options "", error "duplicate embed parameter 'gnu::base64'", error "expected '\\\('", error "expected character string literal", error "expected character string literal", plus 38 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include duplicate embed parameter 'gnu::base64', expected '\\\(', expected character string literal, expected parameter name, expected '\\\)', plus 4 more.
