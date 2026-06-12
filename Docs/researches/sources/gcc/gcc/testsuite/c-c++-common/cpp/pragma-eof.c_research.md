# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-eof.c

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent. Top-of-file commentary says: { dg-require-effective-target fopenmp } { dg-additional-options -fopenmp } { dg-error "expected" "" { target *-*-* } .+3 } Make sure we see pragma_eol even though lacking new line. The harness directives request require-effective-target fopenmp, additional-options -fopenmp, error "expected" "" { target *-*-*.

## Important APIs/Data Structures
Relevant pragma payloads include omp parallel.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as expected are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are require-effective-target fopenmp, additional-options -fopenmp, error "expected" "" { target *-*-*. Recorded expectation fragments include expected.
