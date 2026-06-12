# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-target-indirect-1.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests `declare target indirect` parsing, constant-expression rules, and lowering markers. It uses `declare-target-indirect-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `begin`, `end`, `declare`. Preprocessor selectors and constants: `X`, `Y`.

## Control Flow
The source contains little runtime logic beyond annotated declarations or target/task stubs. The test's real control flow is the compiler pipeline: parse `begin`, `end`, `declare`, then check 5 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp"`, `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 5 expected `dg-error` diagnostics. Build flags of interest: `"-fopenmp"`, `"-Wno-deprecated-openmp"`.
