# Research: sources/gcc/gcc/tree-affine.h

## Purpose
`tree-affine.h` defines GCC's public affine-combination representation for tree expressions and declares the helper routines implemented in `tree-affine.cc`.

## Important APIs/data structures
- `MAX_AFF_ELTS` is fixed at `8`, bounding the number of explicit terms tracked.
- `class aff_comb_elt`
  - `tree val`
  - `widest_int coef`
- `class aff_tree`
  - `tree type`
  - `poly_widest_int offset`
  - `unsigned n`
  - `aff_comb_elt elts[MAX_AFF_ELTS]`
  - `tree rest`
- Public operations:
  - construction/manipulation: `aff_combination_const`, `aff_combination_elt`, `aff_combination_scale`, `aff_combination_mult`, `aff_combination_add`, `aff_combination_add_elt`, `aff_combination_remove_elt`, `aff_combination_convert`
  - conversion: `tree_to_aff_combination`, `aff_combination_to_tree`, `tree_to_aff_combination_expand`, `aff_combination_expand`, `unshare_aff_combination`
  - analysis: `aff_combination_constant_multiple_p`, `get_inner_reference_aff`, `aff_comb_cannot_overlap_p`
  - cache lifecycle: `free_affine_expand_cache`
  - debugging: `debug_aff`
- Inline predicates:
  - `aff_combination_type`
  - `aff_combination_zero_p`
  - `aff_combination_const_p`
  - `aff_combination_singleton_var_p`

## Control flow
The header has only tiny inline predicates:
- `aff_combination_zero_p` returns true for null input or for an affine form with `n == 0` and zero offset.
- `aff_combination_const_p` treats null or zero-element combinations as constant.
- `aff_combination_singleton_var_p` identifies the common `±x` shape with zero offset and one element.

All other control flow is delegated to `tree-affine.cc`.

## Dependencies
- Uses GCC core numeric and tree types: `tree`, `widest_int`, `poly_widest_int`, `hash_map`.
- Forward-declares `class name_expansion` for the SSA-expansion cache API.
- Assumes inclusion in contexts where GCC tree and wide-int infrastructure are already available.

## Integration points
- This header is the shared contract for optimization passes that need affine normalization and address arithmetic.
- The cache-based expansion APIs let callers manage lifetime of recursive SSA expansions without knowing the internal cache element layout.
- Inline predicates are cheap screening helpers for clients that need fast structural checks before invoking heavier conversions.

## Risks
- `MAX_AFF_ELTS` is part of the public contract; changing it affects precision, memory footprint, and behavior of clients that depend on bounded expansion.
- The `rest` field is easy for callers to ignore even though it represents precision loss once the explicit term budget is exceeded.
- The comments note subtle type constraints: element sizes must match `type`, and coefficients are sign-extended from `type` precision regardless of signedness.

## Test/build signals
- The header is guarded by `#ifndef GCC_TREE_AFFINE_H`.
- Inline predicates encode expected invariants and are a low-level sanity surface for unit-style consumers.
- Correct builds depend on clients respecting the representation rules documented in comments, especially around pointer types and `rest`.
