# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/dir-only-3.c

## Purpose
This file targets `-fdirectives-only` preprocessing, stressing whether GCC can preserve directive semantics while skipping full macro-expanded tokenization. Top-of-file commentary says: Contributed by Ollie Wild <aaw@google.com>. The harness directives request do preprocess, options "-fdirectives-only -H", message "dir-only-3a\.h\n\[^\n\]*dir-only-3b\.h\n\[^\n\]*dir-only-3a\.h\n" "include guard check" { target *-*-*.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <aaw@google.com>, "-fdirectives-only -H", " ", "dir-only-3a.h", "dir-only-3b.h".

## Control Flow
The test first brings in "dir-only-3a.h", "dir-only-3b.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "dir-only-3a.h", "dir-only-3b.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as dir-only-3a\.h\n\[^\n\]*dir-only-3b\.h\n\[^\n\]*dir-only-3a\.h\n are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, options "-fdirectives-only -H", message "dir-only-3a\.h\n\[^\n\]*dir-only-3b\.h\n\[^\n\]*dir-only-3a\.h\n" "include guard check" { target *-*-*. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include dir-only-3a\.h\n\[^\n\]*dir-only-3b\.h\n\[^\n\]*dir-only-3a\.h\n.
