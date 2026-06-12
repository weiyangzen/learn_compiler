# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-17.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do run } { dg-options "--embed-dir=${srcdir}/c-c++-common/cpp/embed-dir" } { dg-additional-options "-std=gnu99" { target c } } The harness directives request do run, options "--embed-dir=${srcdir, additional-options "-std=gnu99" { target c.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_embed, #embed. Declared test entrypoints include main. Key macros defined locally are BONORUM_ET_MALORUM, C.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_embed ("." gnu::base64 ("")) != __STDC_EMBED_EMPTY__, __has_embed ("." gnu::base64 ("SA==")) != __STDC_EMBED_FOUND__, __has_embed ("." prefix(-) suffix (-) if_empty (-) __gnu__::__base64__ ("SA==")) != __STDC_EMBED_FOUND__, __has_embed ("." gnu::__base64__ ("SGU=")) != __STDC_EMBED_FOUND__, plus 10 more. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do run, options "--embed-dir=${srcdir, additional-options "-std=gnu99" { target c. Because the file is marked `dg-do run`, both compilation and runtime behavior are part of the expected signal.
