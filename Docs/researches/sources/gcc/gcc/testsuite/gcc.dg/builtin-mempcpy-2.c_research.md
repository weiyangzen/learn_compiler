# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-mempcpy-2.c

## Purpose
Testsuite role: `compile`. Indirectly unused result. It distinguishes cases where `__builtin_mempcpy` can be lowered to `__builtin_memcpy` because the returned end pointer is unused.

## Important APIs/Data Structures
Key builtin coverage: __builtin_mempcpy, __builtin_memcpy Defined functions: test_unused_indirect, test_used_in_expr. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Each helper isolates one data-flow shape for the mempcpy result: fully unused, returned directly, used in pointer arithmetic, unused on all paths, or used on only one path. The optimizer dump count is the oracle.

## Dependencies
Harness dependencies: dg-options=-O1 -fdump-tree-optimized.

## Integration Points
It integrates with middle-end builtin folding by scanning GIMPLE, release-SSA, or optimized dumps for the presence or absence of assertion/folding artifacts.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O1 -fdump-tree-optimized. Final checks: scan-tree-dump-times "__builtin_memcpy" 2 "optimized", scan-tree-dump-times "__builtin_mempcpy" 3 "optimized".
