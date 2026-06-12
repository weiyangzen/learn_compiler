# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-mapper-10.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite tests user-defined mapper parsing, redeclaration rules, and mapper-driven target mapping expansion. It uses `declare-mapper-10.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `f`. Important types or type aliases: `S`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\)`, `{ scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\)`, `{ scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\)`.

## Control Flow
The source contains little runtime logic beyond annotated declarations or target/task stubs. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check 3 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-gimple"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. `dg-final` scans contribute 3 post-compile validation points. Build flags of interest: `"-fdump-tree-gimple"`.
