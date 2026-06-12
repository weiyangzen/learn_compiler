# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-mempcpy-1.c

## Purpose
Testsuite role: `compile`. Basic MRE from bug report. It distinguishes cases where `__builtin_mempcpy` can be lowered to `__builtin_memcpy` because the returned end pointer is unused.

## Important APIs/Data Structures
Key builtin coverage: __builtin_mempcpy, __builtin_memcpy Defined functions: test_bare. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: test_bare.

## Dependencies
Harness dependencies: dg-options=-fdump-tree-lower.

## Integration Points
It integrates with middle-end builtin folding by scanning GIMPLE, release-SSA, or optimized dumps for the presence or absence of assertion/folding artifacts.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -fdump-tree-lower. Final checks: scan-tree-dump "__builtin_memcpy" "lower".
