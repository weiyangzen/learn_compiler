# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/alloca_instruments_all_paddings.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `alloca instruments all paddings`. The harness mode is driven by `run`.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `main`. The exercised APIs are ordinary calls such as `foo`, `aligned`, `assert`, `__asan_region_is_poisoned`, `main`. Header dependencies visible in the source are `"sanitizer/asan_interface.h"`, `<assert.h>`. Important data shapes include arrays `str[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses `for` loops, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on compile-time headers `"sanitizer/asan_interface.h"`, `<assert.h>`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting.

## Test/build signals
- Harness action: run.
