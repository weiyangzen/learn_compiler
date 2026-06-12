# Research: sources/gcc/gcc/algol68/a68-parser-moids-equivalence.cc

## Purpose

`a68-parser-moids-equivalence.cc` implements structural mode equivalence for the Algol 68 frontend. Its job is to answer whether two `MOID_T` graphs represent the same mode, including recursive structs, procedures, rows, refs, unions, and special display-related series modes. This is a foundational predicate used by higher-level mode balancing and coercion logic.

## Important APIs and Data Structures

The exported entry point is `a68_prove_moid_equivalence(MOID_T *p, MOID_T *q)`.

Internal helpers are:

- `are_modes_equivalent`: the main recursive comparator,
- `are_packs_equivalent`: compares ordered `PACK_T` lists and optionally field names,
- `is_united_subset`: checks whether every member mode in one union pack appears structurally in another,
- `are_united_packs_equivalent`: defines union equality as mutual subset inclusion.

The key data structures are:

- `MOID_T`: mode graph nodes with attributes such as `REF_SYMBOL`, `ROW_SYMBOL`, `STRUCT_SYMBOL`, `PROC_SYMBOL`, and `UNION_SYMBOL`,
- `PACK_T`: ordered field/parameter/member lists for structs, procedures, unions, and display modes,
- `POSTULATE_T`: a cycle-breaking assumption list stored in `A68(top_postulate)` while recursively comparing self-referential modes.

## Control Flow

`a68_prove_moid_equivalence` snapshots the current postulate stack, calls `are_modes_equivalent`, then frees any postulates added during the proof and restores the prior stack. That keeps the comparison side-effect free for callers.

`are_modes_equivalent` applies a sequence of increasingly expensive tests:

1. reject null or error modes,
2. accept pointer identity,
3. reject mismatched attributes or dimensions,
4. treat `STANDARD` modes as equivalent only by identity,
5. accept direct `EQUIVALENT` links or already-postulated pairs,
6. compare `INDICANT` modes by bound node identity or indicant text,
7. recurse structurally based on the mode constructor.

Constructor-specific behavior is:

- `REF`, `ROW`, and `FLEX` compare their `sub` mode recursively,
- `STRUCT` and non-nullary `PROC` temporarily postulate equivalence between the two recursive shells before descending into their packs to avoid infinite recursion,
- `UNION` compares packs as unordered sets via mutual subset tests,
- nullary `PROC` compares only result modes,
- `SERIES_MODE` and `STOWED_MODE` compare their packs directly.

For structs, field names matter unless the caller explicitly disables that check, which the procedure comparison does for argument names.

## Dependencies

This file depends on shared mode-graph infrastructure from `a68.h`:

- `MOID`, `PACK`, `TEXT`, `NODE`, `ATTRIBUTE`, `DIM`, `EQUIVALENT`, and the `IS(...)` macros,
- postulate management helpers `a68_make_postulate`, `a68_is_postulated_pair`, and `a68_free_postulate_list`,
- sentinel globals such as `NO_MOID`, `NO_PACK`, `NO_TEXT`, `M_ERROR`, and `A68(top_postulate)`.

Its external library dependencies are light: it needs string comparison from the C runtime and generic GCC headers for core types.

## Integration Points

This predicate is a leaf semantic service used by other mode-related phases rather than a phase driver itself. In practice it supports:

- mode balancing and coercibility decisions in the mode checker,
- union/component reasoning where structural rather than nominal identity is required,
- prelude-defined equivalences such as `STRING` vs. `FLEX [] CHAR` that are represented through explicit `EQUIVALENT` links.

Because it handles recursive modes with postulates, it is also part of the machinery that makes user-defined recursive structs and procedures comparable at all.

## Risks

- Recursive mode comparison is only safe because of the postulate stack. Any bug in saving, restoring, or freeing `A68(top_postulate)` would leak assumptions across unrelated proofs.
- Unions are compared as unordered mutual subsets. That matches set-like semantics, but it intentionally ignores original declaration order.
- Struct field-name comparison has a special exception for null names in hidden prelude fields. Changes around that path can break compatibility with the standard environment.
- `INDICANT` equivalence falls back to string equality when node identity differs. That is useful for separately constructed equivalent indicants, but it is a looser rule than pure pointer identity.

## Test/Build Signals

Good signals for this file are:

- recursive mode declarations should compare without infinite recursion,
- procedure parameter names should not affect equivalence, while struct field names normally should,
- unions with the same components in different orders should compare equivalent,
- prelude-defined aliases that use `EQUIVALENT` links should be recognized immediately without deep structural traversal.
