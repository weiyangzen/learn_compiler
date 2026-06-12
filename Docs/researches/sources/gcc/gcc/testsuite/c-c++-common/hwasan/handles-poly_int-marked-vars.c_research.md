# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/handles-poly_int-marked-vars.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `handles-poly_int-marked-vars.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`, `main`.
- Global state/declarations that carry the test condition: `int i, j = 0`, `char a[12]`.
- Compiler builtins visible in the source: `__builtin_bcmp`, `__builtin_memset`.

## Control Flow
The source is split across 2 functions (foo, main), each modeling a separate test case or helper path. It contains 2 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect. Conditional branches appear 1 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape.

## Dependencies
- Direct includes: `<arm_sve.h>`.
- Compilation flags pinned by the test: `-march=armv8.6-a+sve -fsanitize-address-use-after-scope`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `compile { target aarch64-*-*`.
- Pinned build flags: `-march=armv8.6-a+sve -fsanitize-address-use-after-scope`.
