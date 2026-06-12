# Research: sources/gcc/gcc/algol68/a68-moids-sorting.cc

## Purpose
This file defines a stable ordering for modes, primarily so union packs can be normalized before comparison or later processing.

## Important APIs/Data Structures
The public entry point is `a68_sort_union_packs(MOID_T *m)`.
Internal helpers are `mode_ordering`, `packs_ordering`, `add_mode_to_pack_sorted`, and `sort_union_pack`.
The code works over `MOID_T`, `PACK_T`, and the global postulate list used to break recursive-structure comparison cycles.

## Control Flow
`mode_ordering` is the central comparator. It first compares basic attributes such as mode kind and dimension, then recurses structurally for refs, rows, flex modes, structs, unions, procedures, series, and stowed modes.
Struct and proc comparisons install temporary postulates to avoid infinite recursion while comparing recursive shapes.
Union comparisons sort both packs before comparing them.
`a68_sort_union_packs` walks the moid list and normalizes only union packs.

## Dependencies
The file depends on structural mode helpers from the moid subsystem, especially postulate management and equality/recursion support exposed through `a68.h`.
It does not touch lowering directly; it is a semantic normalization utility.

## Integration Points
Union balancing, subset checks, and equality/coercion logic rely on consistent pack order, directly or indirectly.
This file helps ensure equivalent unions compare equivalently even if their source declaration order differed.

## Risks
The ordering is semantic infrastructure, so subtle comparator mistakes can ripple into equality, canonicalization, balancing, and union lowering.
Because comparison mutates union packs by sorting them in place, callers must be comfortable with canonicalization as a side effect.

## Test/Build Signals
Local build signals are the absence of recursion blowups during ordering of recursive structs/procs and consistent comparator results.
Regression value comes from tests that compare unions with permuted alternative order and confirm they normalize identically.

