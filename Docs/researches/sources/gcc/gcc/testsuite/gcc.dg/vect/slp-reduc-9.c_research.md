# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-9.c

## Purpose
Acts as a compile-only loop-aware SLP reduction test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `bar`

## Control Flow
- The file contains 1 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_int_mult`

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- Alignment assumptions are part of the scenario. Changes in peeling, versioning, or unaligned-access legalization can invalidate dump expectations even if code generation stays correct.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "Loop contains only SLP stmts" "vect" }`; `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" }`; `dg-final { scan-tree-dump "vectorized 1 loops" "vect" }`
