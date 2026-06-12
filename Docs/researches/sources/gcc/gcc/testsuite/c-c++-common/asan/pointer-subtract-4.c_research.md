# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/pointer-subtract-4.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `ERROR: AddressSanitizer: invalid-pointer-pair`. The harness mode is driven by `run { target pthread_h`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `thread_main`, `main`. The exercised APIs are ordinary calls such as `thread_main`, `pthread_barrier_wait`, `main`, `pthread_barrier_init`, `pthread_create`, `pthread_join`, `pthread_barrier_destroy`. Header dependencies visible in the source are `<unistd.h>`, `<pthread.h>`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer: invalid-pointer-pair` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<unistd.h>`, `<pthread.h>`, harness-supplied compiler flags `"-fsanitize=address,pointer-subtract"`, `"-pthread" { target pthread`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run { target pthread_h.
- Primary compiler options: "-fsanitize=address,pointer-subtract".
- Additional compiler options: "-pthread" { target pthread.
- Skip conditions: "no pthread_barrier" { *-*-darwin*.
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer: invalid-pointer-pair`.
