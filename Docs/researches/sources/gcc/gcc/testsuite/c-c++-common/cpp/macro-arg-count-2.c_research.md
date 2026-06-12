# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/macro-arg-count-2.c

## Purpose
This file is a focused GCC preprocessor regression or feature test whose directives and expected diagnostics define the contract under test. Top-of-file commentary says: { dg-options "-traditional-cpp" } The harness directives request options "-traditional-cpp", line "def_of_MACRO_1", line "use_of_MACRO_1", error "-:macro 'MACRO_1' requires 2 arguments, but only 1 given" "" { target c, plus 13 more.

## Important APIs/Data Structures
Declared test entrypoints include test_1, test_2, test_3, test_4. Key macros defined locally are MACRO_1, MACRO_2, MACRO_3, MACRO_4.

## Control Flow
Executable logic is concentrated in test_1, test_2, test_3, test_4, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as -:macro 'MACRO_1' requires 2 arguments, but only 1 given, macro 'MACRO_1' requires 2 arguments, but only 1 given, -: macro .MACRO_1. defined here, 'MACRO_1' was not declared in this scope, plus 6 more are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are options "-traditional-cpp", line "def_of_MACRO_1", line "use_of_MACRO_1", error "-:macro 'MACRO_1' requires 2 arguments, but only 1 given" "" { target c, error "macro 'MACRO_1' requires 2 arguments, but only 1 given" "" { target c++, message "-: macro .MACRO_1. defined here" "" { target *-*-*, plus 11 more. Recorded expectation fragments include -:macro 'MACRO_1' requires 2 arguments, but only 1 given, macro 'MACRO_1' requires 2 arguments, but only 1 given, -: macro .MACRO_1. defined here, 'MACRO_1' was not declared in this scope, had not yet been defined, plus 5 more.
