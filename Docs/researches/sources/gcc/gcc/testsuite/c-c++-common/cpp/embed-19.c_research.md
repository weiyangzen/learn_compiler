# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-19.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. Top-of-file commentary says: { dg-do run } { dg-options "--embed-dir=${srcdir}/c-c++-common/cpp/embed-dir -save-temps -fdirectives-only" } { dg-additional-options "-std=gnu99" { target c } } The harness directives request do run, options "--embed-dir=${srcdir, additional-options "-std=gnu99" { target c.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-std=gnu99", "embed-1.c".

## Control Flow
The test first brings in "embed-1.c", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "embed-1.c". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do run, options "--embed-dir=${srcdir, additional-options "-std=gnu99" { target c. Because the file is marked `dg-do run`, both compilation and runtime behavior are part of the expected signal.
