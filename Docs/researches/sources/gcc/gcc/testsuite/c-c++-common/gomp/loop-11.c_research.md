# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-11.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is OpenMP directives, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- The file is intentionally minimal; the important surface is the exact directive syntax embedded in the test.

## Control Flow
- No top-level function body was detected; the file acts as a declaration- or pragma-only parser test.

## Dependencies
- Direct includes: "loop-8.c".
- Harness-supplied build flags: "-O2 -fwrapv".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-O2 -fwrapv"
