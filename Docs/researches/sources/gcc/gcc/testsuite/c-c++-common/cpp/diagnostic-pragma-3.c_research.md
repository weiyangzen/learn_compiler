# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/diagnostic-pragma-3.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) preprocessor/82335. Top-of-file commentary says: This is like diagnostic-pragma-2.c, but handles the case where everything is wrapped inside a macro, which previously caused additional issues tracked in PR preprocessor/82335. The harness directives request do compile, additional-options "-save-temps -Wattributes -Wtype-limits".

## Important APIs/Data Structures
Declared test entrypoints include test1, test2. Key macros defined locally are B, E, X, Y, WRAP, PRAGMA, PUSH_IGN, POP, plus 1 more.

## Control Flow
Executable logic is concentrated in test1, test2, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile, additional-options "-save-temps -Wattributes -Wtype-limits". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
