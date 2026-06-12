# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/defaultmap-5.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks `defaultmap(...)` parsing and how target lowering classifies scalar, aggregate, and pointer data. It uses `defaultmap-5.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `target`. Local helper/API symbols: `f`. Important types or type aliases: `s`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "#pragma omp target defaultmap\\(firstprivate\\)" 1 "orig`, `{ scan-tree-dump-times "#pragma omp target defaultmap\\(firstprivate:all\\)" 1 "`, `{ scan-tree-dump-times "#pragma omp target defaultmap\\(tofrom:all\\)" 1 "origin`, and 3 more.

## Control Flow
The source primarily routes control through `f`. The test's real control flow is the compiler pipeline: parse `target`, then check 6 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-original -fdump-tree-gimple"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-final` scans contribute 6 post-compile validation points. Build flags of interest: `"-fdump-tree-original -fdump-tree-gimple"`.
