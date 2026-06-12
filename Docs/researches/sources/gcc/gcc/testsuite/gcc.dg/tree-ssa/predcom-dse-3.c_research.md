# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/predcom-dse-3.c

## Purpose
This run-time tree-SSA test targets predictive commoning / DSE interaction. It drives the compiler through 6 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission.

## Important APIs and Data Structures
- Defined routines: `check`, `foo1`, `foo2`, `foo3`, `foo4`, `main`
- Forward declarations / external hooks: `abort`
- Top-level objects: `int arr1[105] = {2, 3, 5, 7, 11, 13, 0}`, `int arr2[105] = {2, 3, 5, 7, 11, 13, 0}`, `int arr3[105] = {2, 3, 5, 7, 11, 13, 0}`, `int arr4[105] = {2, 3, 5, 7, 11, 13, 0}`
- Pragmas shaping code generation: `#pragma GCC novector`

## Control Flow
Primary routines are `check`, `foo1`, `foo2`, `foo3`, `foo4`, `main`. The file-level flow uses 1 `if`, 5 `for`, 1 `return`. Pragmas influence the loop/statement shape: `#pragma GCC novector`.

## Dependencies
- Declared external or forward symbols: `abort`
- Library/runtime call sites: `abort`, `check`, `foo1`, `foo2`, `foo3`, `foo4`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `pcom-details-blocks`.
- Final validation uses scan directives such as `scan-tree-dump-not`, `scan-tree-dump-times`.
- Run-mode execution makes the source participate in both compilation and the testsuite runtime oracle.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.
- Oracle routines such as `abort` or `link_error` only sample selected paths, so nearby optimizer regressions may still escape detection.

## Test/Build Signals
- Mode directives: `dg-do run`
- Build flags: `dg-options "-O2 -fno-tree-vectorize -fno-inline -fno-tree-loop-distribute-patterns -fpredictive-commoning -fdump-tree-pcom-details-blocks"`
- Named dump consumers: `pcom-details-blocks`
- Scan primitives detected: `scan-tree-dump-not`, `scan-tree-dump-times`
