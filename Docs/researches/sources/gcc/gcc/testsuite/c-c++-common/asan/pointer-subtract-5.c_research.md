# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/pointer-subtract-5.c

## Purpose
This file is a AddressSanitizer regression test. The leading comment frames it as: PR middle-end/108543 The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `f`. The exercised APIs are ordinary calls such as `f`. Important data shapes include structs `S`, typedefs `S`.

## Control flow
Control is partitioned across helper routines `f`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on harness-supplied compiler flags `"-fsanitize=address -fno-sanitize=kernel-address -fsanitize=pointer-subtract"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting.

## Test/build signals
- Harness action: compile.
- Primary compiler options: "-fsanitize=address -fno-sanitize=kernel-address -fsanitize=pointer-subtract".
