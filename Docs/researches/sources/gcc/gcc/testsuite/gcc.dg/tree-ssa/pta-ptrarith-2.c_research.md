# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pta-ptrarith-2.c

## Purpose
This compile-only tree-SSA test targets points-to analysis. It drives the compiler through 1 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission. A nearby comment frames the intent as: "p points to { i }".

## Important APIs and Data Structures
- Defined routines: `foo`
- Forward declarations / external hooks: `abort`

## Control Flow
Primary routines are `foo`. The file-level flow uses 1 `return`.

## Dependencies
- Declared external or forward symbols: `abort`
- Library/runtime call sites: `abort`, `foo`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `ealias-details`.
- Final validation uses scan directives such as `scan-tree-dump`.
- Compile-mode execution means the observable contract is the generated IR/dump content, not a standalone program interface.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.
- Oracle routines such as `abort` or `link_error` only sample selected paths, so nearby optimizer regressions may still escape detection.

## Test/Build Signals
- Mode directives: `dg-do compile`
- Build flags: `dg-options "-O2 -fno-tree-forwprop -fno-tree-ccp -fdump-tree-ealias-details"`
- Named dump consumers: `ealias-details`
- Scan primitives detected: `scan-tree-dump`
