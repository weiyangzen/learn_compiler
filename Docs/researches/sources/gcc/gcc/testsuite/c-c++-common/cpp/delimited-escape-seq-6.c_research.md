# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/delimited-escape-seq-6.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. Top-of-file commentary says: P2290R3 - Delimited escape sequences { dg-do compile } { dg-require-effective-target wchar } { dg-options "-std=gnu99 -Wno-c++-compat -Wno-unicode" { target c } } { dg-options "-std=gnu++20 -Wno-unicode" { target c++ } } The harness directives request do compile, require-effective-target wchar, options "-std=gnu99 -Wno-c++-compat -Wno-unicode" { target c, options "-std=gnu++20 -Wno-unicode" { target c++, plus 3 more.

## Important APIs/Data Structures
Key macros defined locally are z, a.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as empty delimited escape sequence; treating it as separate tokens, '\\\\u\\\{' not terminated with '\\\}' after \\\\u\\\{; treating it as separate tokens, '\\\\u\\\{' not terminated with '\\\}' after \\\\u\\\{12; treating it as separate tokens are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile, require-effective-target wchar, options "-std=gnu99 -Wno-c++-compat -Wno-unicode" { target c, options "-std=gnu++20 -Wno-unicode" { target c++, bogus "empty delimited escape sequence; treating it as separate tokens", bogus "'\\\\u\\\{' not terminated with '\\\, plus 1 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include empty delimited escape sequence; treating it as separate tokens, '\\\\u\\\{' not terminated with '\\\}' after \\\\u\\\{; treating it as separate tokens, '\\\\u\\\{' not terminated with '\\\}' after \\\\u\\\{12; treating it as separate tokens.
