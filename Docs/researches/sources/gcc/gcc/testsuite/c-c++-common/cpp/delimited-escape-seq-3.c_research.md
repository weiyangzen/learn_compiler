# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/delimited-escape-seq-3.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. Top-of-file commentary says: P2290R3 - Delimited escape sequences { dg-do compile } { dg-require-effective-target wchar } { dg-options "-std=gnu99 -Wno-c++-compat" { target c } } { dg-options "-std=c++23" { target c++ } } The harness directives request do compile, require-effective-target wchar, options "-std=gnu99 -Wno-c++-compat" { target c, options "-std=c++23" { target c++, plus 20 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-std=gnu99 -Wno-c++-compat", "-std=c++23", "\u{}", "empty delimited escape sequence", "\u{12", plus 24 more.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __cplusplus.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as empty delimited escape sequence, '\\\\u\\{' not terminated with '\\}' after, is not a valid universal character, '\\\\x\\{' not terminated with '\\}' after, plus 3 more are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile, require-effective-target wchar, options "-std=gnu99 -Wno-c++-compat" { target c, options "-std=c++23" { target c++, error "empty delimited escape sequence", error "'\\\\u\\{' not terminated with '\\, plus 18 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include empty delimited escape sequence, '\\\\u\\{' not terminated with '\\}' after, is not a valid universal character, '\\\\x\\{' not terminated with '\\}' after, hex escape sequence out of range, plus 2 more.
