# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/Wtrailing-whitespace-2.c

## Purpose
This file probes preprocessor whitespace diagnostics, confirming exact warning locations and exemptions for leading or trailing whitespace. Top-of-file commentary says: { dg-do compile { target { c || c++11 } } } { dg-options "-Wtrailing-whitespace=blanks" } The harness directives request do compile { target { c || c++11, options "-Wtrailing-whitespace=blanks", warning "trailing whitespace" "" { target *-*-*, warning "trailing whitespace" "" { target *-*-*, plus 9 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-Wtrailing-whitespace=blanks", "trailing whitespace", "backslash and newline separated by space".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as trailing whitespace, backslash and newline separated by space are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile { target { c || c++11, options "-Wtrailing-whitespace=blanks", warning "trailing whitespace" "" { target *-*-*, warning "trailing whitespace" "" { target *-*-*, warning "backslash and newline separated by space" "" { target *-*-*, warning "backslash and newline separated by space" "" { target *-*-*, plus 7 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include trailing whitespace, backslash and newline separated by space.
