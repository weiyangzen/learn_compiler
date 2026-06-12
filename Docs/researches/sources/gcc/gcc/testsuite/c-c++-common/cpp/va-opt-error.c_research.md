# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/va-opt-error.c

## Purpose
This file exercises `__VA_OPT__` parsing and expansion rules, usually to distinguish accepted GNU/C++20 forms from pedantic or invalid ones. Top-of-file commentary says: { dg-do preprocess } { dg-options "-std=gnu99" { target c } } { dg-options "-std=c++2a" { target c++ } } The harness directives request do preprocess, options "-std=gnu99" { target c, options "-std=c++2a" { target c++, warning "'__VA_OPT__' can only appear", plus 15 more.

## Important APIs/Data Structures
Key macros defined locally are ERR1, ERR2, ERR3, ERR4, ERR5, ERR6, ERR7, ERR8, plus 6 more.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as '__VA_OPT__' can only appear, can only appear, unterminated '__VA_OPT__', unterminated, plus 2 more are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=gnu99" { target c, options "-std=c++2a" { target c++, warning "'__VA_OPT__' can only appear", warning "can only appear", warning "can only appear", plus 13 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include '__VA_OPT__' can only appear, can only appear, unterminated '__VA_OPT__', unterminated, may not appear, plus 1 more.
