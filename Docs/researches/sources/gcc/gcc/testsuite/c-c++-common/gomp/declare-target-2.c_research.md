# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-target-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite validates `declare target` region forms, clause combinations, and mappability checks. It uses `declare-target-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `end`, `threadprivate`. Local helper/API symbols: `foo`. Important types or type aliases: `S`.

## Control Flow
The source contains little runtime logic beyond annotated declarations or target/task stubs. The test's real control flow is the compiler pipeline: parse `declare`, `end`, `threadprivate`, then check 26 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp"`, `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 26 expected `dg-error` diagnostics. Build flags of interest: `"-fopenmp"`, `"-Wno-deprecated-openmp"`.
