# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-mapper-9.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests user-defined mapper parsing, redeclaration rules, and mapper-driven target mapping expansion. It uses `declare-mapper-9.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`. Local helper/API symbols: `foo`. Important types or type aliases: `Q`, `R`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `declare`, then check 4 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. The file encodes 4 expected `dg-error` diagnostics. Related diagnostics are tied together with 4 `dg-note` anchors.
