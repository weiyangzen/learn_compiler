# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-mapper-8.c

## Purpose
This feature-status compile test in GCC's `c-c++-common/gomp` suite tests user-defined mapper parsing, redeclaration rules, and mapper-driven target mapping expansion. It uses `declare-mapper-8.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `main`. Important types or type aliases: `Q`, `R`, `R2`.

## Control Flow
The source primarily routes control through `main`. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check no explicit diagnostic or dump assertions.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. Feature-status expectations add 1 `dg-message` checks.
