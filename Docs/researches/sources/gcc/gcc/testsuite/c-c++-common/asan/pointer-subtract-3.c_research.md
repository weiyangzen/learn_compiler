# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/pointer-subtract-3.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `pointer subtract 3`. The harness mode is driven by `run { target pthread_h`.

## Important APIs and data structures
Defined entry points/helpers include `thread_main`, `main`. The exercised APIs are ordinary calls such as `thread_main`, `pthread_barrier_wait`, `main`, `pthread_barrier_init`, `pthread_create`, `pthread_join`, `pthread_barrier_destroy`. Header dependencies visible in the source are `<unistd.h>`, `<pthread.h>`. Important data shapes include arrays `threads[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on compile-time headers `<unistd.h>`, `<pthread.h>`, harness-supplied compiler flags `"-fsanitize=address,pointer-subtract"`, `"-pthread" { target pthread`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting.

## Test/build signals
- Harness action: run { target pthread_h.
- Primary compiler options: "-fsanitize=address,pointer-subtract".
- Additional compiler options: "-pthread" { target pthread.
- Skip conditions: "no pthread_barrier" { *-*-darwin*.
