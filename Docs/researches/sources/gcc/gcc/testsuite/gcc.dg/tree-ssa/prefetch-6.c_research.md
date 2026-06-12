# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/prefetch-6.c

## Purpose
This compile-only tree-SSA test targets prefetch insertion. It drives the compiler through 1 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission. A nearby comment frames the intent as: "Here, we should use non-temporal prefetch instruction.".

## Important APIs and Data Structures
- Macros: `N`, `K`
- Defined routines: `test`
- Top-level objects: `double a[N][N]`

## Control Flow
Primary routines are `test`. The file-level flow uses 10 `for`, 1 `return`.

## Dependencies
- Library/runtime call sites: `here`, `test`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `aprefetch-details`.
- Final validation uses scan directives such as `scan-tree-dump-times`.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.

## Test/Build Signals
- Build flags: `dg-options "-O2 -fno-tree-vectorize -fprefetch-loop-arrays -march=amdfam10 --param simultaneous-prefetches=100 --param min-insn-to-prefetch-ratio=6 -fdump-tree-aprefetch-details"`
- Named dump consumers: `aprefetch-details`
- Scan primitives detected: `scan-tree-dump-times`
