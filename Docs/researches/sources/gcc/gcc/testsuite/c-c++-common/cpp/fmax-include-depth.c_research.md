# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/fmax-include-depth.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. Top-of-file commentary says: { dg-do preprocess } { dg-options "-fmax-include-depth=1" } The harness directives request do preprocess, options "-fmax-include-depth=1", error "'#include' nested depth 1 exceeds maximum of 1 \\\(use '-fmax-include-depth=DEPTH' to increase the maximum\\\)".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-fmax-include-depth=1", "fmax-include-depth-1b.h".

## Control Flow
The test first brings in "fmax-include-depth-1b.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "fmax-include-depth-1b.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. Diagnostic text fragments such as '#include' nested depth 1 exceeds maximum of 1 \\\(use '-fmax-include-depth=DEPTH' to increase the maximum\\\) are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, options "-fmax-include-depth=1", error "'#include' nested depth 1 exceeds maximum of 1 \\\(use '-fmax-include-depth=DEPTH' to increase the maximum\\\)". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include '#include' nested depth 1 exceeds maximum of 1 \\\(use '-fmax-include-depth=DEPTH' to increase the maximum\\\).
