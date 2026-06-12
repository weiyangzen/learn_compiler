# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/defaultmap-4.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks `defaultmap(...)` parsing and how target lowering classifies scalar, aggregate, and pointer data. It uses `defaultmap-4.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `target`. Local helper/API symbols: `foo`. Preprocessor selectors and constants: `N`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump "pragma omp target.*defaultmap\\(present:aggregate\\) map\\(for`, `{ scan-tree-dump "pragma omp target.*defaultmap\\(present:aggregate\\) map\\(for`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `target`, then check 2 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-gimple"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 2 post-compile validation points. Build flags of interest: `"-fdump-tree-gimple"`.
