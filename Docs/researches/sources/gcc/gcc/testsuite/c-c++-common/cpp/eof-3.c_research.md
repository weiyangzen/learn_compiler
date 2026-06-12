# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/eof-3.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. It is tagged to guard regression case(s) preprocess/95183. Top-of-file commentary says: PR preprocess/95183 { dg-do preprocess } { dg-additional-options "-include $srcdir/c-c++-common/cpp/eof-2.h" } { dg-regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n} } The harness directives request do preprocess, additional-options "-include $srcdir/c-c++-common/cpp/eof-2.h", regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n.

## Important APIs/Data Structures
The important test surface is the raw preprocessing syntax itself rather than reusable functions or data structures.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, additional-options "-include $srcdir/c-c++-common/cpp/eof-2.h", regexp {[^\n]*eof-2.h:4:21: error: unterminated argument list invoking macro 'f'\n. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
