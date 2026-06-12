# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/combined-1.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks how combined `parallel for` scheduling variants lower into the expected libgomp entrypoints. It uses `combined-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `parallel`, `for`. Local helper/API symbols: `foo`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "GOMP_parallel_loop_maybe_nonmonotonic_runtime" 3 "optimi`.

## Control Flow
A single helper function emits the combined construct three ways: directly, and then as equivalent split `parallel` plus `for` spelling variants. The final dump directives confirm that all spellings lower to the same runtime entrypoint flavor.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-O1 -fopenmp -fdump-tree-optimized"`. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 1 post-compile validation points. Build flags of interest: `"-O1 -fopenmp -fdump-tree-optimized"`.
