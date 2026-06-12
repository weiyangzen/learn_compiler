# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/openacc-define-1.c

## Purpose
This file verifies that language mode or options cause the correct predefined parallelism macros to appear or stay absent. Top-of-file commentary says: { dg-do preprocess } { dg-require-effective-target fopenacc } The harness directives request do preprocess, require-effective-target fopenacc.

## Important APIs/Data Structures
The important test surface is the raw preprocessing syntax itself rather than reusable functions or data structures.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as _OPENACC.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, require-effective-target fopenacc. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
