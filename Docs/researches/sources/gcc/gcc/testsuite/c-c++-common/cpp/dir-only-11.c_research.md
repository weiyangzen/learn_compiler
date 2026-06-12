# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/dir-only-11.c

## Purpose
This file targets `-fdirectives-only` preprocessing, stressing whether GCC can preserve directive semantics while skipping full macro-expanded tokenization. It is tagged to guard regression case(s) preprocessor/123273. Top-of-file commentary says: PR preprocessor/123273 { dg-do preprocess } { dg-options -fdirectives-only } \\ /""" The harness directives request do preprocess, options -fdirectives-only.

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
Primary harness signals are do preprocess, options -fdirectives-only. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
