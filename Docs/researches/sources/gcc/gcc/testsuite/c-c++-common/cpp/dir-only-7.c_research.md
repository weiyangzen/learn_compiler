# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/dir-only-7.c

## Purpose
This file targets `-fdirectives-only` preprocessing, stressing whether GCC can preserve directive semantics while skipping full macro-expanded tokenization. Top-of-file commentary says: { dg-do preprocess } { dg-options "-std=c++11" { target c++ } } { dg-options "-std=gnu99" { target c } } { dg-additional-options -fdirectives-only } The harness directives request do preprocess, options "-std=c++11" { target c++, options "-std=gnu99" { target c, additional-options -fdirectives-only.

## Important APIs/Data Structures
Key macros defined locally are bob, HERE, CPP_NUM.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as !bob, HERE, CPP_NUM. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=c++11" { target c++, options "-std=gnu99" { target c, additional-options -fdirectives-only. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
