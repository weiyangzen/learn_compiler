# Research: sources/gcc/gcc/testsuite/c-c++-common/conflict-markers-11.c

## Purpose
This file is a parser negative test that ensures merge-conflict markers are diagnosed instead of being mis-tokenized as valid source. Top-of-file commentary says: Verify that we only report conflict markers at the start of lines. The harness directives request error "expected identifier|expected unqualified-id", error "expected identifier|expected unqualified-id", error "expected identifier|expected unqualified-id".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <<<<<<< HEAD /* { dg-error ".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as expected identifier|expected unqualified-id are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are error "expected identifier|expected unqualified-id", error "expected identifier|expected unqualified-id", error "expected identifier|expected unqualified-id". Recorded expectation fragments include expected identifier|expected unqualified-id.
