# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/delimited-escape-seq-2.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. Top-of-file commentary says: P2290R3 - Delimited escape sequences { dg-do compile } { dg-options "-std=gnu99 -Wno-c++-compat" { target c } } { dg-options "-std=c++23" { target c++ } } The harness directives request do compile, options "-std=gnu99 -Wno-c++-compat" { target c, options "-std=c++23" { target c++.

## Important APIs/Data Structures
Declared test entrypoints include test.

## Control Flow
Executable logic is concentrated in test, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile, options "-std=gnu99 -Wno-c++-compat" { target c, options "-std=c++23" { target c++. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal.
