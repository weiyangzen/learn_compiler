# Research: sources/gcc/gcc/testsuite/c-c++-common/conflict-markers-10.c

## Purpose
This file is a parser negative test that ensures merge-conflict markers are diagnosed instead of being mis-tokenized as valid source. Top-of-file commentary says: { dg-options "-fdiagnostics-show-caret" } The harness directives request options "-fdiagnostics-show-caret", error "conflict marker", begin-multiline-output "", end-multiline-output "", plus 6 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "-fdiagnostics-show-caret", <<<<<<< HEAD /* { dg-error ", "conflict marker".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as conflict marker are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are options "-fdiagnostics-show-caret", error "conflict marker", begin-multiline-output "", end-multiline-output "", error "conflict marker", begin-multiline-output "", plus 4 more. Recorded expectation fragments include conflict marker.
