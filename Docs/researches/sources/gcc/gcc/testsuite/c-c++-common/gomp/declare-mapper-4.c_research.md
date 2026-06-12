# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-mapper-4.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite tests user-defined mapper parsing, redeclaration rules, and mapper-driven target mapping expansion. It uses `declare-mapper-4.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `foo`, `bar`. Important types or type aliases: `Y`, `Z`, `P`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times {mapper_binding\(struct Y,omp declare mapper ~1Y\) mapper`, `{ scan-tree-dump {mapper_binding\(struct Z,omp declare mapper ~1Z\) mapper_bindi`, `{ scan-tree-dump {mapper_binding\(struct Z,#pragma omp declare mapper \(struct Z`, and 2 more.

## Control Flow
The source primarily routes control through `foo`, `bar`. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check 5 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-original"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. `dg-final` scans contribute 5 post-compile validation points. Build flags of interest: `"-fdump-tree-original"`.
