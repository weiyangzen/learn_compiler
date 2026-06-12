# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/Wheader-guard-2.c

## Purpose
This file is part of the header-guard warning matrix, checking which include guard layouts GCC accepts or warns about under `-Wall`. It is tagged to guard regression case(s) preprocessor/96842. Top-of-file commentary says: PR preprocessor/96842 { dg-do preprocess } { dg-options "-Wheader-guard" } The harness directives request do preprocess, options "-Wheader-guard", warning "header guard 'WHEADER_GUARD_2' followed by '#define' of a different macro" "" { target *-*-*, message "'WHEADERGUARD2' is defined here; did you mean 'WHEADER_GUARD_2'\\\?" "" { target *-*-*.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-Wheader-guard", "Wheader-guard-2.h", " ".

## Control Flow
The test first brings in "Wheader-guard-2.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "Wheader-guard-2.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as header guard 'WHEADER_GUARD_2' followed by '#define' of a different macro, 'WHEADERGUARD2' is defined here; did you mean 'WHEADER_GUARD_2'\\\? are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, options "-Wheader-guard", warning "header guard 'WHEADER_GUARD_2' followed by '#define' of a different macro" "" { target *-*-*, message "'WHEADERGUARD2' is defined here; did you mean 'WHEADER_GUARD_2'\\\?" "" { target *-*-*. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include header guard 'WHEADER_GUARD_2' followed by '#define' of a different macro, 'WHEADERGUARD2' is defined here; did you mean 'WHEADER_GUARD_2'\\\?. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
