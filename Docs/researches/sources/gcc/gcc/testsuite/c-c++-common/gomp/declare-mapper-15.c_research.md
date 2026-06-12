# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/declare-mapper-15.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite tests user-defined mapper parsing, redeclaration rules, and mapper-driven target mapping expansion. It uses `declare-mapper-15.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `target`. Local helper/API symbols: `main`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times {map\(struct:s \[len: 4\]\) map\(alloc:s\.a \[len: [0-9]+`, `{ scan-tree-dump-times {map\(release:s\.a \[len: 4\]\) map\(release:s\.b \[len: `, `{ scan-tree-dump-times {map\(struct:s \[len: 4\]\) map\(alloc:s\.a \[len: [0-9]+`, and 7 more.

## Control Flow
The source primarily routes control through `main`. The test's real control flow is the compiler pipeline: parse `declare`, `target`, then check 10 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp -fdump-tree-gimple"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Mapping and target metadata are easy to regress because front-end clause parsing and later lowering stages must agree on storage categories and symbol reachability.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. `dg-final` scans contribute 10 post-compile validation points. Build flags of interest: `"-fopenmp -fdump-tree-gimple"`.
