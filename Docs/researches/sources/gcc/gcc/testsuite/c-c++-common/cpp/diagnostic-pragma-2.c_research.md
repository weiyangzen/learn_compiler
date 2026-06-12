# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/diagnostic-pragma-2.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. Top-of-file commentary says: { dg-do compile } The harness directives request do compile, bogus "attribute directive ignored", bogus "attribute directive ignored", bogus "in expansion of macro", plus 1 more.

## Important APIs/Data Structures
Declared test entrypoints include test1. Key macros defined locally are B, E, X, Y.

## Control Flow
Executable logic is concentrated in test1, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as attribute directive ignored, in expansion of macro are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile, bogus "attribute directive ignored", bogus "attribute directive ignored", bogus "in expansion of macro", bogus "in expansion of macro". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include attribute directive ignored, in expansion of macro.
