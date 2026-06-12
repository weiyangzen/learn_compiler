# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/va-opt-8.c

## Purpose
This file exercises `__VA_OPT__` parsing and expansion rules, usually to distinguish accepted GNU/C++20 forms from pedantic or invalid ones. It is tagged to guard regression case(s) preprocessor/103415. Top-of-file commentary says: PR preprocessor/103415 { dg-do run } { dg-options "-std=gnu99" { target c } } { dg-options "-std=c++20" { target c++ } } The harness directives request do run, options "-std=gnu99" { target c, options "-std=c++20" { target c++.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_strcmp, __builtin_abort. Declared test entrypoints include main. Key macros defined locally are n, o.

## Control Flow
Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do run, options "-std=gnu99" { target c, options "-std=c++20" { target c++. Because the file is marked `dg-do run`, both compilation and runtime behavior are part of the expected signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
