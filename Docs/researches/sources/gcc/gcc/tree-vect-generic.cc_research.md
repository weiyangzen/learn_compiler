# Research: sources/gcc/gcc/tree-vect-generic.cc

## Purpose
This file is GCC's generic vector-operation lowering pass. It walks GIMPLE assignments after vectorization or other vector-producing transforms and rewrites unsupported vector expressions into forms the backend can implement: scalarized per-element code, word-parallel bit tricks, smaller supported vector modes, or explicit constructors and permutes. Its main job is to keep vector IR legal when the target lacks a direct optab pattern for the original operation.

## Important APIs/Data Structures
The central helper API is the `gimplify_build1` / `gimplify_build2` / `gimplify_build3` trio, which emits new GIMPLE before the current iterator and preserves source locations. Nearly every lowering path uses these wrappers.

`tree_vec_extract` is the key extraction primitive. It tries to resimplify a `BIT_FIELD_REF` through `gimple_match_op` and falls back to constructing a manual SSA assignment when simplification cannot safely proceed, such as around abnormal PHIs.

The file organizes elementwise lowering through the `elem_op_func` callback type and helpers such as `do_unop`, `do_binop`, `do_compare`, `do_plus_minus`, `do_negate`, and conversion-specific callbacks. These are consumed by generic drivers like `expand_vector_piecewise`, `expand_vector_parallel`, `expand_vector_addition`, and `expand_vector_comparison`.

Important transformation entry points are:
- `expand_vector_condition` for `VEC_COND_EXPR`
- `optimize_vector_constructor` for repeated-base constructors
- `lower_vec_perm` for `VEC_PERM_EXPR`
- `expand_vector_scalar_condition` for scalar `COND_EXPR` producing BLKmode vectors
- `expand_vector_conversion` for `IFN_VEC_CONVERT` and widening/narrowing conversion patterns
- `expand_vector_operations_1` for per-statement dispatch
- `expand_vector_operations` for whole-function traversal

Caching state is limited but important: `vector_inner_type`, `vector_last_type`, and `vector_last_nunits` memoize word-mode vector types built by `build_word_mode_vector_type`.

## Control Flow
`expand_vector_operations` is the pass body used by both `veclower` and `veclower2`. It scans every basic block and statement, invokes `expand_vector_operations_1`, then performs EH cleanup and folds leftover internal calls such as `IFN_LOOP_DIST_ALIAS` when needed.

`expand_vector_operations_1` is the main dispatcher. It first filters out non-assignment statements except for internal `IFN_VEC_CONVERT` calls. It then special-cases high-level vector forms in this order:
- `VEC_PERM_EXPR` goes to `lower_vec_perm`
- `VEC_COND_EXPR` goes to `expand_vector_condition`
- scalar `COND_EXPR` returning BLKmode vectors goes to `expand_vector_scalar_condition`
- vector constructors may be canonicalized by `optimize_vector_constructor`

For ordinary unary and binary vector assignments, the function rejects cases that should stay untouched, such as plain moves, view-converts, and some widening or packing opcodes it does not know how to scalarize. It also detects uniform vectors and tries to replace vector/vector work with scalar work plus splat when direct scalar optabs exist.

If the statement still needs lowering, the pass queries backend support through optabs and `get_compute_type`. That decision feeds `expand_vector_operation`, which chooses one of several strategies:
- keep the operation in a smaller or alternate supported vector mode
- use word-parallel lowering for integer add/sub/neg when element packing allows it
- expand comparisons or conditions into constructors of scalar element results
- recognize constant-operand multiply/divmod idioms
- fall back to `expand_vector_piecewise`

`expand_vector_piecewise` and `expand_vector_parallel` are the generic scalarization engines. They iterate over known constant subparts, extract operands with `tree_vec_extract`, invoke the selected callback, collect element results in constructor vectors, and replace the original RHS with a constant vector or general constructor depending on whether all produced elements are constant.

`lower_vec_perm` first checks for directly supported constant or variable permutes, then recognizes vector shift-left and shift-right idioms expressed as permutes. If no target support applies, it builds the result element-by-element using `vector_element`, masking indices as required by GCC's permutation semantics.

`expand_vector_conversion` is the most layered path. It first tries indirect supported conversion chains, then specialized pack/unpack idioms for narrowing and widening, and only after that falls back to piecewise `do_vec_conversion`.

The pass ends by replacing the original RHS tree in place and updating the statement. Two pass wrappers expose the same lowering body with slightly different scheduling metadata: `pass_lower_vector` and `pass_lower_vector_ssa`.

## Dependencies
The file depends on GIMPLE and SSA construction utilities, tree folding, CFG iteration, vector constant builders, and backend optab queries. It uses:
- `optab_for_tree_code`, `can_implement_p`, `optab_handler`, and `insn_data` to ask what the target can do
- `gimple_build`, `force_gimple_operand_gsi`, `gsi_insert_*`, and `update_stmt` to rewrite IR
- vector helpers such as `tree-vector-builder.h`, `vec-perm-indices.h`, and `build_vector_type_for_mode`
- matching and simplification support from `gimple-match.h` and `gimple-fold.h`
- vectorizer-facing utilities from `tree-vectorizer.h`

It also relies on target mode properties like `word_mode`, endianness, BLKmode handling, and whether vector boolean types are represented as integer bitmasks.

## Integration Points
This file is part of the vectorizer backend-cleanup path. Earlier vectorization passes can generate abstract vector GIMPLE that is not directly implementable; this pass legalizes that IR before later RTL expansion.

It integrates directly with:
- target optab support, using backend mode availability to decide whether to keep vector operations or scalarize them
- vectorizer-produced internal forms like `IFN_VEC_CONVERT`, vector boolean masks, and `IFN_LOOP_DIST_ALIAS`
- GIMPLE EH maintenance, via `maybe_clean_eh_stmt` and dead-edge purging after statement expansion
- pass scheduling through `make_pass_lower_vector` and `make_pass_lower_vector_ssa`

The file also serves as a fallback for targets with partial vector support: unsupported operations are kept semantically correct by materializing explicit constructors rather than abandoning vectorized code entirely.

## Risks
The biggest correctness risk is the amount of structural rewriting around existing SSA and EH state. The file itself notes that piecewise expansion can create wrong EH behavior unless EH cleanup runs afterward.

Variable-length vectors are intentionally excluded from some scalarization paths, especially `nunits_for_known_piecewise_op`, because introducing elementwise accesses before proving target support would be unsafe.

Performance risk is explicit and user-visible. Several paths issue `-Wvector-operation-performance` warnings when they must expand conditions, shuffles, or conversions piecewise, which can turn nominally vector code back into scalar per-element work.

There is also backend-coupling risk. Many paths depend on subtle optab mode relationships, signedness rules, vector boolean encodings, and endianness. A wrong compute-type choice or mode assumption can silently choose an inefficient or invalid fallback.

Finally, constructor and SSA simplification logic is opportunistic rather than exhaustive. `tree_vec_extract`, `vector_element`, and constructor optimization try to fold through nearby definitions, but only in narrow forms, so compile-time behavior can vary with small IR-shape changes.

## Test/Build Signals
The file exposes two explicit GIMPLE passes, `veclower` and `veclower2`, both of which request SSA updates and one of which also requests CFG cleanup. That is a strong signal that its expected build-time validation is GCC's normal post-pass verifier pipeline.

Multiple code paths emit `OPT_Wvector_operation_performance` warnings, which provides a user-facing signal when fallback lowering happened. Comments also document target-sensitive optimizations such as packed integer add/sub tricks, rotate decomposition, permute-to-shift recognition, and conversion-pack/unpack selection, all of which are natural regression-test surfaces.

Because the pass touches EH, internal functions, and vector constructors, useful regression coverage would come from GCC tests that exercise unsupported vector ops, boolean mask conditions, `VEC_PERM_EXPR`, `IFN_VEC_CONVERT`, and targets with differing direct optab support.
