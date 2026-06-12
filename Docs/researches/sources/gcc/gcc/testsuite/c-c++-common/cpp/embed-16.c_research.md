# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-16.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do preprocess } { dg-options "" } The harness directives request do preprocess, options "", error "duplicate embed parameter 'gnu::offset'", error "expected '\\\('", plus 16 more.

## Important APIs/Data Structures
Primary builtins/operators under test are #embed, __has_embed. Key macros defined locally are FOO.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as 1 + __has_embed (__FILE__ gnu::offset(1) __gnu__::__offset__(1)) /* { dg-error "duplicate embed parameter 'gnu::offset'" } */, 1 + __has_embed (__FILE__ __gnu__::__offset__ prefix() suffix()) /* { dg-error "expected '\\\('" } */, 1 + __has_embed (__FILE__ gnu::offset(1/0)) /* { dg-error "division by zero in #embed" } */, 1 + __has_embed (__FILE__ gnu::offset(+ + +)) /* { dg-error "operator '\\\+' has no right operand" } */, plus 5 more.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as duplicate embed parameter 'gnu::offset', expected '\\\(', division by zero in #embed, operator '\\\+' has no right operand, plus 3 more are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, options "", error "duplicate embed parameter 'gnu::offset'", error "expected '\\\('", error "division by zero in #embed", error "operator '\\\+' has no right operand", plus 14 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include duplicate embed parameter 'gnu::offset', expected '\\\(', division by zero in #embed, operator '\\\+' has no right operand, 'defined' in '#embed' parameter, plus 2 more.
