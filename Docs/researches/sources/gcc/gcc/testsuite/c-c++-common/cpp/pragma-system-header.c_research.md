# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-system-header.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) preprocessor/114436. Top-of-file commentary says: { dg-do preprocess } PR preprocessor/114436 The harness directives request bogus "this warning should not be output", do preprocess.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "pragma-system-header-2.h", "this warning should not be output".

## Control Flow
The test first brings in "pragma-system-header-2.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "pragma-system-header-2.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as this warning should not be output are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are bogus "this warning should not be output", do preprocess. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include this warning should not be output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
