# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/defaultmap-3.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite checks `defaultmap(...)` parsing and how target lowering classifies scalar, aggregate, and pointer data. It uses `defaultmap-3.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `f1`, `f2`, `f3`, `foo`, `bar`. Important types or type aliases: `S`. Preprocessor selectors and constants: `N`.

## Control Flow
The source primarily routes control through `f1`, `f2`, `f3`. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check 4 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 4 expected `dg-error` diagnostics. Feature-status expectations add 3 `dg-message` checks. Build flags of interest: `"-Wno-deprecated-openmp"`.
