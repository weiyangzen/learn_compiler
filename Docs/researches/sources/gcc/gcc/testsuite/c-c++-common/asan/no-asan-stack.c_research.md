# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/no-asan-stack.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `no asan stack`. The harness mode is driven by `compile { target { { i?86-*-linux* x86_64-*-linux* x86_64-*-freebsd*`.

## Important APIs and data structures
Defined entry points/helpers include `main`. The exercised APIs are ordinary calls such as `main`, `memcmp`. Header dependencies visible in the source are `<string.h>`. Important data shapes include arrays `a1[1D]`, `a2[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on compile-time headers `<string.h>`, harness-supplied compiler flags `"--param asan-stack=0"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. `dg-final` checks make the file sensitive to post-pass dumps, so the integration boundary includes GCC internal pass naming and emitted dump text.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Tree-dump assertions are especially fragile because harmless pass refactoring can rename dumps or alter statement spelling.

## Test/build signals
- Harness action: compile { target { { i?86-*-linux* x86_64-*-linux* x86_64-*-freebsd*.
- Primary compiler options: "--param asan-stack=0".
