# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-push-pop-utf8.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. It is tagged to guard regression case(s) preprocessor/109704. Top-of-file commentary says: { dg-do preprocess } { dg-options "-std=c11 -pedantic" { target c } } { dg-options "-std=c++11 -pedantic" { target c++ } } { dg-additional-options "-Wall" } PR preprocessor/109704 Verify basic operations for different ex The harness directives request do preprocess, options "-std=c11 -pedantic" { target c, options "-std=c++11 -pedantic" { target c++, additional-options "-Wall", plus 19 more.

## Important APIs/Data Structures
Key macros defined locally are x, xπ. Relevant pragma payloads include push_macro("$x"), pop_macro("$x"), push_macro("x$"), pop_macro("x$"), push_macro("\u03B1x"), pop_macro("\u03B1x"), plus 35 more.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as !$x, !x$, !\u03B1x, !x\u03B1, plus 14 more. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as ., extra tokens are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, options "-std=c11 -pedantic" { target c, options "-std=c++11 -pedantic" { target c++, additional-options "-Wall", bogus ".", bogus ".", plus 17 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include ., extra tokens. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
