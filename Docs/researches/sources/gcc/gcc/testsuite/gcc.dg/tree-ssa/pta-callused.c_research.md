# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/pta-callused.c

## Purpose
This compile-only tree-SSA test targets points-to analysis. It drives the compiler through 1 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission.

## Important APIs and Data Structures
- Defined routines: `bar`
- Forward declarations / external hooks: `foo`

## Control Flow
Primary routines are `bar`. The file-level flow uses 1 `if`, 1 `for`, 1 `return`.

## Dependencies
- Declared external or forward symbols: `foo`
- Library/runtime call sites: `bar`, `foo`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `alias-details`.
- Final validation uses scan directives such as `scan-tree-dump`.
- Compile-mode execution means the observable contract is the generated IR/dump content, not a standalone program interface.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.

## Test/Build Signals
- Mode directives: `dg-do compile`
- Build flags: `dg-options "-O2 --param max-fields-for-field-sensitive=2 -fdump-tree-alias-details"`
- Named dump consumers: `alias-details`
- Scan primitives detected: `scan-tree-dump`
