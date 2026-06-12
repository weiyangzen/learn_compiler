# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-diagnostic-loc-2.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) c/118838. Top-of-file commentary says: PR c/118838 { dg-do compile } { dg-additional-options "-Wunknown-pragmas" } Make sure the warnings are suppressed as expected. The harness directives request do compile, additional-options "-Wunknown-pragmas".

## Important APIs/Data Structures
Key macros defined locally are MACRO.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile, additional-options "-Wunknown-pragmas". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
