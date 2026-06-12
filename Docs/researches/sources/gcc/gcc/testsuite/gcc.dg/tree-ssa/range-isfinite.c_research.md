# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/range-isfinite.c

## Purpose
This compile-only tree-SSA test targets range propagation on math predicates. It drives the compiler through 4 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission.

## Important APIs and Data Structures
- Defined routines: `test1`, `test2`, `test3`, `test4`
- Forward declarations / external hooks: `link_error`
- Builtin-centric operations: `__builtin_isfinite`, `__builtin_isinf`

## Control Flow
Primary routines are `test1`, `test2`, `test3`, `test4`. The file-level flow uses 4 `if`.

## Dependencies
- Headers: `<math.h>`
- Declared external or forward symbols: `link_error`
- Compiler builtins: `__builtin_isfinite`, `__builtin_isinf`
- Library/runtime call sites: `link_error`, `test1`, `test2`, `test3`, `test4`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `evrp`.
- Final validation uses scan directives such as `scan-tree-dump-not`.
- Compile-mode execution means the observable contract is the generated IR/dump content, not a standalone program interface.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.
- Oracle routines such as `abort` or `link_error` only sample selected paths, so nearby optimizer regressions may still escape detection.

## Test/Build Signals
- Mode directives: `dg-do compile`
- Build flags: `dg-options "-O2 -fdump-tree-evrp"`
- Named dump consumers: `evrp`
- Scan primitives detected: `scan-tree-dump-not`
