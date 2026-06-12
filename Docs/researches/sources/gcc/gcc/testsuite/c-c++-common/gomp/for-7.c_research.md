# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/for-7.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite covers canonical loop recognition and lowering for `omp for` schedules and increments. It uses `for-7.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `for`. Local helper/API symbols: `foo`, `bar`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "GOMP_loop_nonmonotonic_runtime_start" 1 "ompexp"`, `{ scan-tree-dump-times "GOMP_loop_nonmonotonic_runtime_next" 1 "ompexp"`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `for`, then check 2 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp -fdump-tree-ompexp"`. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Loop-canonicalization and nesting diagnostics are sensitive to parser changes, especially around labels, attributes, and side statements in intervening code.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 2 post-compile validation points. Build flags of interest: `"-fopenmp -fdump-tree-ompexp"`.
