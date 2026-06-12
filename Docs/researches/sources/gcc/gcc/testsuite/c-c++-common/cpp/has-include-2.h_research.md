# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-include-2.h

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) preprocessor/110558. Top-of-file commentary says: PR preprocessor/110558

## Important APIs/Data Structures
The important test surface is the raw preprocessing syntax itself rather than reusable functions or data structures.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
The only external dependency is the GCC testsuite harness plus whatever front-end feature the raw source is intended to exercise.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
