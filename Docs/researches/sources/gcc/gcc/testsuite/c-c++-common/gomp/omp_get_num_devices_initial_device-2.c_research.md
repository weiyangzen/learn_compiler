# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/omp_get_num_devices_initial_device-2.c

## Purpose
Checks optimizer knowledge about `omp_get_num_devices` and `omp_get_initial_device`, especially constant folding without offloading. In this file the main surface area is OpenMP directives, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- OpenMP/runtime APIs mentioned: `omp_get_num_devices`, `omp_get_initial_device`, `omp_initial_device`.

## Control Flow
- No top-level function body was detected; the file acts as a declaration- or pragma-only parser test.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-O1 -fdump-tree-optimized -fno-builtin-omp_get_num_devices -fno-builtin-omp_get_initial_device".
- External/runtime symbols referenced from the file: `omp_get_num_devices`, `omp_get_initial_device`, `omp_initial_device`.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-O1 -fdump-tree-optimized -fno-builtin-omp_get_num_devices -fno-builtin-omp_get_initial_device"
- `dg-final`: 3 post-pass scan/check directive(s), typically for optimized dump validation.
