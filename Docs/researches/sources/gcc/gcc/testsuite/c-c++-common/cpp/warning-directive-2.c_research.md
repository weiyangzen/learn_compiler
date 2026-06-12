# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/warning-directive-2.c

## Purpose
This file validates diagnostic emission for warning-producing directives or pragmas, primarily through expected preprocess-time messages. Top-of-file commentary says: { dg-do preprocess } { dg-options "-std=gnu99 -fdiagnostics-show-option -Werror=cpp" { target c } } { dg-options "-fdiagnostics-show-option -Werror=cpp" { target c++ } } { dg-message "some warnings being treated as error The harness directives request do preprocess, options "-std=gnu99 -fdiagnostics-show-option -Werror=cpp" { target c, options "-fdiagnostics-show-option -Werror=cpp" { target c++, message "some warnings being treated as errors" "" {target "*-*-*", plus 1 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-fdiagnostics-show-option -Werror=cpp", "some warnings being treated as errors", " {target ", "Printed", "\", plus 1 more.

## Control Flow
Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as some warnings being treated as errors, \ are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=gnu99 -fdiagnostics-show-option -Werror=cpp" { target c, options "-fdiagnostics-show-option -Werror=cpp" { target c++, message "some warnings being treated as errors" "" {target "*-*-*", error "\"Printed\" .-Werror=cpp.". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include some warnings being treated as errors, \.
