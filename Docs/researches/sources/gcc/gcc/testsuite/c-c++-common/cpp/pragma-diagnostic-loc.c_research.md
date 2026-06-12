# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-diagnostic-loc.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) preprocessor/114423. Top-of-file commentary says: { dg-do preprocess } PR preprocessor/114423 Check that we now issue diagnostics at the location of the _Pragma instead of an invalid location. The harness directives request do preprocess, warning "1:warning1", warning "11:warning2", note "in expansion of macro", plus 3 more.

## Important APIs/Data Structures
Key macros defined locally are P, S. Relevant pragma payloads include GCC poison xyz /* { dg-note "poisoned here" } */.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as 1:warning1, 11:warning2, 6:warning3, 7:attempt to use poisoned are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, warning "1:warning1", warning "11:warning2", note "in expansion of macro", warning "6:warning3", note "poisoned here", plus 1 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include 1:warning1, 11:warning2, 6:warning3, 7:attempt to use poisoned. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
