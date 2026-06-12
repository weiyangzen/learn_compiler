# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/defaultmap-2.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks `defaultmap(...)` parsing and how target lowering classifies scalar, aggregate, and pointer data. It uses `defaultmap-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `foo`, and 1 more. Important types or type aliases: `S`. Preprocessor selectors and constants: `N`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump "firstprivate\\(sc1\\)" "gimple"`, `{ scan-tree-dump "map\\(tofrom:ar1" "gimple"`, `{ scan-tree-dump "map\\(tofrom:ag1" "gimple"`, and 29 more.

## Control Flow
The source primarily routes control through `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, and 3 more. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check 32 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-gimple"`, `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 32 post-compile validation points. Build flags of interest: `"-fdump-tree-gimple"`, `"-Wno-deprecated-openmp"`.
