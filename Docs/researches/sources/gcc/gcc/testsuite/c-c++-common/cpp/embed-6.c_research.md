# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-6.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do preprocess } { dg-options "-M -nostdinc --embed-dir=${srcdir}/c-c++-common/cpp/embed-dir" } { dg-final { scan-file embed-6.i "(^|\\n)embed-6.o:" } } { dg-final { scan-file embed-6.i "embed-6.c" } } { dg-final { s The harness directives request do preprocess, options "-M -nostdinc --embed-dir=${srcdir, final { scan-file embed-6.i "(^|\\n)embed-6.o:", final { scan-file embed-6.i "embed-6.c", plus 6 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_embed, #embed.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_embed ("embed-1.c"), 1 || __has_embed ("embed-2.c").

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, options "-M -nostdinc --embed-dir=${srcdir, final { scan-file embed-6.i "(^|\\n)embed-6.o:", final { scan-file embed-6.i "embed-6.c", final { scan-file embed-6.i "c-c..-common/cpp/embed-dir/magna-carta.txt", final { scan-file embed-6.i "c-c..-common/cpp/embed-dir/embed-1.inc", plus 4 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
