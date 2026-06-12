# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/eof-2.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. It is tagged to guard regression case(s) preprocess/95183. Top-of-file commentary says: PR preprocess/95183 { dg-do preprocess } { dg-regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n} } The harness directives request do preprocess, regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n.

## Important APIs/Data Structures
Key macros defined locally are f.

## Control Flow
The test first brings in "eof-2.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "eof-2.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
