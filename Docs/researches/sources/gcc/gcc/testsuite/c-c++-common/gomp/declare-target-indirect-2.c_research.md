# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-target-indirect-2.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite tests `declare target indirect` parsing, constant-expression rules, and lowering markers. It uses `declare-target-indirect-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `begin`, `end`, `declare`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump "__attribute__\\\(\\\(omp declare target, omp declare target in`, `{ scan-tree-dump "__attribute__\\\(\\\(omp declare target\\\)\\\)\\\nvoid fn2" "`, `{ scan-tree-dump "__attribute__\\\(\\\(omp declare target indirect, omp declare `, and 4 more.

## Control Flow
The source contains little runtime logic beyond annotated declarations or target/task stubs. The test's real control flow is the compiler pipeline: parse `begin`, `end`, `declare`, then check 7 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp -fdump-tree-gimple"`, `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 7 post-compile validation points. Build flags of interest: `"-fopenmp -fdump-tree-gimple"`, `"-Wno-deprecated-openmp"`.
