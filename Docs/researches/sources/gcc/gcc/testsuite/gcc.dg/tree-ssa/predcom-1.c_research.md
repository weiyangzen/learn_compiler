# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/predcom-1.c

## Purpose
This run-time tree-SSA test targets predictive commoning. It drives the compiler through 3 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission. A nearby comment frames the intent as: "Verify that both loops were transformed and unrolled.".

## Important APIs and Data Structures
- Defined routines: `count_fib`, `count_averages`, `main`
- Forward declarations / external hooks: `abort`
- Top-level objects: `unsigned fib[1000]`, `unsigned avg[1000]`

## Control Flow
Primary routines are `count_fib`, `count_averages`, `main`. The file-level flow uses 2 `if`, 2 `for`, 1 `return`.

## Dependencies
- Declared external or forward symbols: `abort`
- Library/runtime call sites: `abort`, `count_averages`, `count_fib`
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
- Mode directives: `dg-do compile`, `dg-do run`
- Build flags: `dg-options "-O2 -fno-tree-vectorize -funroll-loops --param max-unroll-times=8 -fpredictive-commoning -fdump-tree-pcom-details-blocks"`
- Named dump consumers: `pcom-details-blocks`
- Scan primitives detected: `scan-tree-dump-not`, `scan-tree-dump-times`
