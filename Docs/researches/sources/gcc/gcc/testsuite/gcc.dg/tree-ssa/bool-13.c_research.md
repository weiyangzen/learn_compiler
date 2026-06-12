# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bool-13.c

## Purpose
Exercises boolean canonicalization so comparisons against `0` or `1`, min/max style forms, and branchy boolean merges collapse to simpler SSA boolean expressions.

## Important APIs/Data Structures
- Preprocessor scaffolding: `bool`.
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
Each test is intentionally tiny: a comparison, conditional return, PHI-shaped boolean merge, or min/max-like form emitted by the front end. The optimized flow is validated by checking whether explicit compares, branches, PHIs, or front-end canonical forms disappeared from the relevant dump stage.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O1 -fdump-tree-optimized -fdump-tree-original -fdump-tree-forwprop1 -fdump-tree-forwprop2" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O1 -fdump-tree-optimized -fdump-tree-original -fdump-tree-forwprop1 -fdump-tree-forwprop2" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "MAX_EXPR" 1 "original" } } | { dg-final { scan-tree-dump-times "MIN_EXPR" 1 "original" } } | { dg-final { scan-tree-dump-times "if " 0 "original" } } | { dg-final { scan-tree-dump-times "MAX_EXPR" 0 "forwprop1" } } | { dg-final { scan-tree-dump-times "MIN_EXPR" 0 "forwprop1" } } | { dg-final { scan-tree-dump-times "if " 0 "forwprop1" } }.
