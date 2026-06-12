# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/shifts-3.c

## Purpose
This file is a shift canonicalization regression testcase under `gcc.dg/tree-ssa`, with `shifts-3.c` serving as the reduced input that fixes one optimizer behavior in place. It tests canonicalization of shift sequences, masks, and equivalent arithmetic transforms in optimized GIMPLE. The inline option contract enables -O2 -fdump-tree-optimized-raw. Its success criteria are anchored to tree dumps such as optimized-raw.

## Important APIs/data structures
- Callable surface: f1, __builtin_unreachable, f2, f3, f4, f5, f6.
- GCC builtins referenced directly: __builtin_unreachable.

## Control flow
Execution-relevant entrypoints in the file are f1, __builtin_unreachable, f2, f3, f4, f5, f6. Visible control constructs include 6 `if`, 6 `return`.

## Dependencies
Builtin dependencies: __builtin_unreachable. Compiler flag dependencies: -O2 -fdump-tree-optimized-raw. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 8 time(s). Dump-stage integration points include optimized-raw. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/shifts-3.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
The main risk is middle-end refactoring or dump-format churn that changes the observable optimization signature this testcase scans for.

## Test/build signals
Build/test signal summary: 65 source lines, 1417 bytes, 1 `dg-options` marker(s), 8 `dg-final` marker(s), 7 function-like entrypoint(s), dump coverage for optimized-raw, builtin coverage, directive-driven tree-SSA regression coverage.
