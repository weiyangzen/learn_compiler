# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/normalize-3.c

## Purpose
This file targets Unicode and source-encoding handling in the preprocessor, covering UTF-8 validity, universal character names, or normalization-sensitive identifiers. Top-of-file commentary says: { dg-do preprocess } { dg-options "-std=c99 -Wnormalized=id" { target c } } { dg-options "-Wnormalized=id" { target c++ } } The harness directives request do preprocess, options "-std=c99 -Wnormalized=id" { target c, options "-Wnormalized=id" { target c++, warning "not in NFC", plus 9 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-std=c99 -Wnormalized=id", "-Wnormalized=id", "not in NFC".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as not in NFC are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=c99 -Wnormalized=id" { target c, options "-Wnormalized=id" { target c++, warning "not in NFC", warning "not in NFC", warning "not in NFC", plus 7 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include not in NFC.
