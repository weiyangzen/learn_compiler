# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-30.c

## Purpose
This file is an SSA full redundancy elimination regression testcase under `gcc.dg/tree-ssa`, with `ssa-fre-30.c` serving as the reduced input that fixes one optimizer behavior in place. It validates that equivalent expressions are reused or replaced from dominating values at the FRE stage. DejaGnu executes it as compile. The inline option contract enables -O -ffinite-math-only -fdump-tree-optimized. Its success criteria are anchored to tree dumps such as optimized.

## Important APIs/data structures
- Callable surface: foo, __builtin_fmaf.
- GCC builtins referenced directly: __builtin_fmaf.

## Control flow
Execution-relevant entrypoints in the file are foo, __builtin_fmaf. Visible control constructs include 1 `return`. The code computes the same value along dominating paths so FRE can substitute a previously available SSA name.

## Dependencies
Builtin dependencies: __builtin_fmaf. Compiler flag dependencies: -O -ffinite-math-only -fdump-tree-optimized. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include optimized. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-30.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
FRE tests often couple to precise SSA naming and value-availability reasoning, so harmless internal rewrites may alter dump text.

## Test/build signals
Build/test signal summary: 11 source lines, 287 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 2 function-like entrypoint(s), dump coverage for optimized, builtin coverage, directive-driven tree-SSA regression coverage.
