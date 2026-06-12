# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/predict-2.c

## Purpose
This compile-only tree-SSA test targets branch prediction heuristics. It drives the compiler through 1 defined routine(s) and validates the optimized form rather than providing reusable runtime functionality. The expected outcome is anchored by dump-pattern checks, tree dump emission. A nearby comment frames the intent as: "Combining two predictions together can not be done precisely, so check that result is DS theory.".

## Important APIs and Data Structures
- Defined routines: `test`
- Forward declarations / external hooks: `test2`
- Builtin-centric operations: `__builtin_expect_with_probability`

## Control Flow
Primary routines are `test`. The file-level flow uses 1 `if`.

## Dependencies
- Declared external or forward symbols: `test2`
- Compiler builtins: `__builtin_expect_with_probability`
- Library/runtime call sites: `test`, `test2`
- Harness/target requirements come from DejaGnu directives embedded in the file comments.

## Integration Points
- Compiler flags are injected locally through `dg-options`, so the test is coupled to a specific optimization/pass configuration.
- The file integrates with GCC pass dumps: `profile_estimate`.
- Final validation uses scan directives such as `scan-tree-dump-times`.
- Compile-mode execution means the observable contract is the generated IR/dump content, not a standalone program interface.

## Risks
- Scan-based assertions are brittle against dump wording changes, pass renaming, or harmless IR reshaping.

## Test/Build Signals
- Mode directives: `dg-do compile`
- Build flags: `dg-options "-O2 -fdump-tree-profile_estimate"`
- Named dump consumers: `profile_estimate`
- Scan primitives detected: `scan-tree-dump-times`
