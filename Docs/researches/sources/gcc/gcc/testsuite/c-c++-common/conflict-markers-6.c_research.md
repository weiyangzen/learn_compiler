# Research: sources/gcc/gcc/testsuite/c-c++-common/conflict-markers-6.c

## Purpose
This file is a parser negative test that ensures merge-conflict markers are diagnosed instead of being mis-tokenized as valid source. Top-of-file commentary says: Branch coverage of conflict marker detection: none of these should be reported as conflict markers. The harness directives request error "expected", error "expected", error "expected", error "expected", plus 5 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as << HEAD  /* { dg-error ", <<<< HEAD  /* { dg-error ", <<<<<< HEAD  /* { dg-error ", "expected".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as expected are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are error "expected", error "expected", error "expected", error "expected", error "expected", error "expected", plus 3 more. Recorded expectation fragments include expected.
