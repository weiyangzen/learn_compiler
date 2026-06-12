# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/Wleading-whitespace-2.c

## Purpose
This file probes preprocessor whitespace diagnostics, confirming exact warning locations and exemptions for leading or trailing whitespace. Top-of-file commentary says: { dg-do compile { target { c || c++11 } } } { dg-options "-Wleading-whitespace=spaces" } The harness directives request do compile { target { c || c++11, options "-Wleading-whitespace=spaces", warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, plus 17 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-Wleading-whitespace=spaces", " ".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as whitespace other than spaces in leading whitespace are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile { target { c || c++11, options "-Wleading-whitespace=spaces", warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, warning "whitespace other than spaces in leading whitespace" "" { target *-*-*, plus 15 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include whitespace other than spaces in leading whitespace.
