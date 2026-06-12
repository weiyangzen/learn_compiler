# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/va-opt-7.c

## Purpose
This file exercises `__VA_OPT__` parsing and expansion rules, usually to distinguish accepted GNU/C++20 forms from pedantic or invalid ones. It is tagged to guard regression case(s) preprocessor/101488. Top-of-file commentary says: PR preprocessor/101488 { dg-do preprocess } { dg-options "-std=gnu99" { target c } } { dg-options "-std=c++2a" { target c++ } } The harness directives request do preprocess, options "-std=gnu99" { target c, options "-std=c++2a" { target c++, final { scan-file va-opt-7.i "t1 aa;", plus 38 more.

## Important APIs/Data Structures
Key macros defined locally are f0, f1, f2, f3, f4, f5, f6, f7, plus 10 more.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=gnu99" { target c, options "-std=c++2a" { target c++, final { scan-file va-opt-7.i "t1 aa;", final { scan-file va-opt-7.i "t2 aaa;", final { scan-file va-opt-7.i "t3 aaa;", plus 36 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
