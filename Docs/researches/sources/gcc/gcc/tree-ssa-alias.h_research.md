# Research: sources/gcc/gcc/tree-ssa-alias.h

## Purpose
`tree-ssa-alias.h` is the public interface for GCC's tree-SSA alias oracle and flow-insensitive points-to results. It exposes the core data structures used to describe points-to sets and normalized memory references, plus the query, walk, and dump functions that other optimization passes rely on.

## Important APIs and Data Structures
- `struct pt_solution`: compact representation of a points-to set.
  - abstract flags: `anything`, `nonlocal`, `escaped`, `ipa_escaped`, `null`, `const_pool`
  - summary flags about the bitmap contents: `vars_contains_nonlocal`, `vars_contains_escaped`, `vars_contains_escaped_heap`, `vars_contains_restrict`, `vars_contains_interposable`
  - `bitmap vars`: explicit pointed-to variables
- `class ao_ref`: normalized memory-reference descriptor used by the alias oracle.
  - source tree: `ref`
  - decomposition: `base`, `offset`, `size`, `max_size`
  - cached metadata: `ref_alias_set`, `base_alias_set`, `volatile_p`
  - helper: `max_size_known_p()`
- Alias-oracle construction/query API:
  - `ao_ref_init`
  - `ao_ref_init_from_ptr_and_size`
  - `ao_ref_init_from_ptr_and_range`
  - `ao_ref_base`
  - `ao_ref_alias_set`
  - `ao_ref_base_alias_set`
  - `ao_ref_alias_ptr_type`
  - `ao_ref_base_alias_ptr_type`
  - `ao_ref_alignment`
- Pointer/reference predicates:
  - `ptr_deref_may_alias_global_p`
  - `ptr_derefs_may_alias_p`
  - `ptrs_compare_unequal`
  - `ref_may_alias_global_p`
  - `refs_may_alias_p`
  - `refs_may_alias_p_1`
  - `refs_anti_dependent_p`
  - `refs_output_dependent_p`
- Statement/call predicates:
  - `ref_maybe_used_by_stmt_p`
  - `stmt_may_clobber_global_p`
  - `stmt_may_clobber_ref_p`
  - `stmt_may_clobber_ref_p_1`
  - `call_may_clobber_ref_p`
  - `call_may_clobber_ref_p_1`
  - `stmt_kills_ref_p`
  - `ref_can_have_store_data_races`
- Virtual operand walking API:
  - `get_continuation_for_phi`
  - `walk_non_aliased_vuses`
  - `walk_aliased_vdefs`
  - `enum translate_flags { TR_TRANSLATE, TR_VALUEIZE_AND_DISAMBIGUATE, TR_DISAMBIGUATE }`
- Diagnostics:
  - `dump_alias_info`
  - `dump_points_to_solution`
  - `dump_alias_stats`
  - `dump_points_to_info_for`
  - debug overloads for `pt_solution`
- Points-to analysis entry points from `tree-ssa-structalias.cc`:
  - `compute_may_aliases`
  - `pt_solution_empty_p`
  - `pt_solution_singleton_or_null_p`
  - `pt_solution_includes_global`
  - `pt_solution_includes`
  - `pt_solution_includes_const_pool`
  - `pt_solutions_intersect`
  - `pt_solution_reset`
  - `pt_solution_set`
  - `pt_solution_set_var`
  - global `ipa_escaped_pt`
- Utility inline:
  - `ranges_overlap_p`

## Control Flow
This header does not contain the alias logic itself; it defines the contracts that the implementation follows.

The typical usage pattern is:
1. Build an `ao_ref` from a tree reference or a pointer/size pair.
2. Query base/alias-set metadata lazily through `ao_ref_*`.
3. Call a high-level predicate such as `refs_may_alias_p`, `stmt_may_clobber_ref_p`, or `ref_maybe_used_by_stmt_p`.
4. For memory-SSA traversals, use `walk_non_aliased_vuses` or `walk_aliased_vdefs` with caller callbacks.

`pt_solution` is designed for dataflow consumers that need both coarse abstract categories and precise explicit variable membership. The comments make clear that a full solution is the union of `vars` and the abstract flag set, which is important for interpreting the results of `pt_solution_includes*` and `pt_solutions_intersect`.

## Dependencies
- GCC core tree and GIMPLE types such as `tree`, `gimple`, `gcall`, `gphi`, `edge`, `bitmap`, `alias_set_type`, and `poly_int64`.
- Implementations in:
  - `tree-ssa-alias.cc`
  - `tree-ssa-structalias.cc`
- SSA and alias infrastructure that provides points-to info, alias sets, and memory SSA references.

## Integration Points
- All tree-SSA optimization passes that need memory disambiguation include this header rather than depending on `tree-ssa-alias.cc` internals.
- The split between alias-oracle declarations and structalias declarations makes this header a join point between flow-insensitive points-to analysis and on-demand memory-reference reasoning.
- The walker APIs expose a callback protocol instead of fixed traversal semantics, allowing value numbering, DSE-like scans, and other passes to plug in custom logic while reusing alias filtering.
- `ipa_escaped_pt` gives interprocedural analyses a shared representation for globally escaped memory.

## Risks
- `pt_solution` compresses multiple abstractions into one structure; callers that inspect only `vars` or only flags can misread the effective solution.
- `ao_ref` caches partially computed state, so callers must initialize it through the provided constructors before using lazy accessors.
- Many APIs offer a `bool` that toggles TBAA-based disambiguation. Using different values in different callers can lead to materially different optimization decisions.
- The walker callbacks are intentionally low-level and pointer-heavy; incorrect callback behavior can break the assumptions that alias walkers make about translation and continuation.

## Test/Build Signals
- The header exposes explicit dump/debug hooks, suggesting the implementation is expected to be inspected during compiler dumps and checking builds.
- `ranges_overlap_p` is inline and small, indicating it is a performance-sensitive primitive reused across alias reasoning.
- The `GTY` annotations on `pt_solution` and `ipa_escaped_pt` signal participation in GCC's garbage-collection / PCH machinery, so build correctness depends on this layout staying serialization-safe.
