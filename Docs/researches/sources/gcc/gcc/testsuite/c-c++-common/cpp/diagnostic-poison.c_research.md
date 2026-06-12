# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/diagnostic-poison.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) preprocessor/36887. Top-of-file commentary says: PR preprocessor/36887 { dg-do preprocess } Test that we get the include traced location as well. The harness directives request do preprocess, note "poisoned here", error "attempt to use poisoned", note "poisoned here", plus 1 more.

## Important APIs/Data Structures
Key macros defined locally are LEVEL2. Relevant pragma payloads include GCC poison p1 /* { dg-note "poisoned here" } */.

## Control Flow
The test first brings in "diagnostic-poison.c", which may seed macros, warnings, or nested fixtures before the main assertions run. Conditional preprocessing drives the main decision points through expressions such as LEVEL2.

## Dependencies
Direct include dependencies are "diagnostic-poison.c". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as attempt to use poisoned are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, note "poisoned here", error "attempt to use poisoned", note "poisoned here", error "attempt to use poisoned". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include attempt to use poisoned. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
