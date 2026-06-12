# Research: sources/gcc/gcc/gimple-fold.h

## Purpose
`gimple-fold.h` is the public declaration surface for GIMPLE-level folding and simplification helpers. It exposes APIs used by optimization and lowering passes to fold statements to constants, rebuild calls, synthesize simplified GIMPLE expressions, and create GIMPLE sequences while preserving iterator/update semantics.

## Important APIs/data structures
- `fold_stmt`, `fold_stmt_inplace`, `gimple_fold_stmt_to_constant[_1]`: primary statement-level folding entry points.
- SSA-following callbacks `no_follow_ssa_edges`, `follow_single_use_edges`, `follow_all_ssa_edges`: policy hooks that control how aggressively folders look through SSA definitions.
- `gimplify_and_update_call_from_tree`, `update_gimple_call`, `replace_call_with_value`, `gsi_replace_with_seq_vops`: helpers for call rewriting and iterator-safe replacement.
- Builder families `gimple_build`, `gimple_convert`, `gimple_convert_to_ptrofftype`, `gimple_build_vector[_from_val]`, `gimple_build_round_up`: emit folded GIMPLE into a `gimple_stmt_iterator` or `gimple_seq`.
- Aggregate and vtable helpers such as `fold_ctor_reference`, `fold_const_aggregate_ref`, `gimple_get_virt_method_for_binfo`, `gimple_get_virt_method_for_vtable`.
- Special-case optimization hooks including `optimize_atomic_compare_exchange_p`, `fold_builtin_atomic_compare_exchange`, `gimple_fold_builtin_sprintf`, `gimple_fold_builtin_snprintf`.
- `fold_before_rtl_expansion_p`: small state query keyed off `cfun->curr_properties`.

## Control flow
This header contains declarations plus inline template wrappers. The runtime flow is mainly:
1. A pass obtains a `gimple_stmt_iterator` or `gimple_seq`.
2. It calls one of the folding/building APIs declared here.
3. Inline wrappers create a `gsi_last (*seq)` iterator and forward to the out-of-line implementation with `GSI_CONTINUE_LINKING`.
4. Folding implementations in other translation units may emit statements, replace existing statements, or fold directly to a `tree` constant.

The only real logic present here is argument-count checking via `static_assert` in the `gimple_build` templates and the `fold_before_rtl_expansion_p` property test.

## Dependencies
- Includes `tree-pass.h`, so the interface depends on GCC pass/property definitions.
- Uses core GCC IR types that are declared elsewhere: `tree`, `gimple`, `gimple_seq`, `gimple_stmt_iterator`, `bitmap`, `basic_block`, `combined_fn`, `code_helper`, `location_t`, `poly_uint64`, `tree_vector_builder`.
- Several declarations point explicitly to implementations in other files, notably `gimple-match.cc`.

## Integration points
- Consumed by GIMPLE passes that need to simplify expressions while staying in SSA form.
- Closely coupled to [gimple-iterator.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/gimple-iterator.h) semantics because most builders take `gimple_stmt_iterator *` plus `gsi_iterator_update`.
- Used by instruction-selection and lowering code such as [gimple-isel.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/gimple-isel.cc), which calls `gimple_build` and `gimple_convert` to materialize new statements.

## Risks
- Iterator misuse is easy: many APIs can both emit and fold, so callers need correct `gsi_iterator_update` choices to avoid inserting in the wrong place.
- SSA-following callbacks can change fold power significantly; choosing `follow_all_ssa_edges` vs `no_follow_ssa_edges` affects both optimization quality and safety.
- Several helpers rewrite calls and virtual operands, so incorrect usage can silently desynchronize SSA or memory state.
- The API surface is broad and thinly typed around `tree`, making contract violations hard to catch until later verification passes.

## Test/build signals
- This file is a header-only declaration layer and has no standalone build target.
- Compile-time signals are mainly the `static_assert` checks in the template builders.
- Runtime correctness depends on downstream SSA/CFG verification and the passes that consume these declarations.
- Presence of `fold_before_rtl_expansion_p` shows the API is sensitive to pass pipeline state, so regression tests would usually be pass-order and fold-result based rather than unit tests.
