# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/Wleading-whitespace-1.c

## Purpose
This file probes preprocessor whitespace diagnostics, confirming exact warning locations and exemptions for leading or trailing whitespace. Top-of-file commentary says: { dg-do compile { target { c || c++11 } } } { dg-options "-Wleading-whitespace=blanks" } The harness directives request do compile { target { c || c++11, options "-Wleading-whitespace=blanks", warning "too many consecutive spaces in leading whitespace" "" { target *-*-*, warning "too many consecutive spaces in leading whitespace" "" { target *-*-*, plus 16 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-Wleading-whitespace=blanks", " ", "tab after space in leading whitespace".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as too many consecutive spaces in leading whitespace, tab after space in leading whitespace, whitespace other than spaces and tabs in leading whitespace are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile { target { c || c++11, options "-Wleading-whitespace=blanks", warning "too many consecutive spaces in leading whitespace" "" { target *-*-*, warning "too many consecutive spaces in leading whitespace" "" { target *-*-*, warning "tab after space in leading whitespace" "" { target *-*-*, warning "tab after space in leading whitespace" "" { target *-*-*, plus 14 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include too many consecutive spaces in leading whitespace, tab after space in leading whitespace, whitespace other than spaces and tabs in leading whitespace.
