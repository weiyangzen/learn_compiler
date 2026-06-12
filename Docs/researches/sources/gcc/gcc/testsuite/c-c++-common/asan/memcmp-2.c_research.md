# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/memcmp-2.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `memcmp 2`. The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `foo`. The exercised APIs are ordinary calls such as `foo`; GCC builtins such as `__builtin_memcmp`. Important data shapes include arrays `s0[1D]`, `s1[1D]`.

## Control flow
Control is partitioned across helper routines `foo`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on the default GCC testsuite compile environment. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting.

## Test/build signals
- Harness action: compile.
