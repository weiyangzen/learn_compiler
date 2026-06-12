# Chunk Research: chunk_af333abd98b2_0001

Source: `sources/gcc/gcc/tree-vect-stmts.cc`  
Line range: 1-7830

## Scope

This chunk contains the opening half of GCC's statement vectorization implementation.  It covers statement relevance discovery, cost recording, vector temporary and SSA insertion helpers, load/store access classification, gather/scatter support, vectorized calls and SIMD clone calls, conversions, assignments, shifts, generic arithmetic/logical operations, alignment updates, and the start of OpenMP SIMD scan-store validation.

The chunk ends inside `check_scan_store`; the transformation helper `vectorizable_scan_store` and the rest of store/load vectorization are outside this range.

## APIs and Entry Points

- `stmt_in_inner_loop_p` tests whether a statement belongs to an inner loop relative to the current vectorization context.
- `record_stmt_cost` overloads normalize cost records for statements and SLP nodes, translating gather/scatter loads and stores into gather/scatter cost kinds.
- `is_simple_and_all_uses_invariant`, `vect_stmt_relevant_p`, `process_use`, and `vect_mark_stmts_to_be_vectorized` implement relevance and liveness propagation before vectorization.
- `vect_get_store_cost` and `vect_get_load_cost` model aligned, unaligned, explicitly realigned, and unsupported memory access costs.
- `vect_init_vector`, `vect_get_vec_defs`, `vect_finish_replace_stmt`, and `vect_finish_stmt_generation` are shared code-generation utilities for creating vector SSA names and inserting GIMPLE.
- `prepare_vec_mask` combines a vectorized scalar mask with a loop mask when partial vectors are active.
- `get_load_store_type` is the main memory-access classifier for contiguous, reverse, invariant, elementwise, strided SLP, load/store-lanes, and gather/scatter strategies.
- `vectorizable_call` and `vectorizable_simd_clone_call` analyze and transform scalar calls into vector internal functions, target builtins, byte-swap permutations, `GOMP_SIMD_LANE` index vectors, or SIMD clone calls.
- `vectorizable_conversion`, `vectorizable_assignment`, `vectorizable_shift`, and `vectorizable_operation` handle core non-memory scalar statement classes.
- `ensure_base_align`, `get_group_alias_ptr_type`, `scan_operand_equal_p`, `scan_store_can_perm_p`, and the visible part of `check_scan_store` support alignment and OpenMP SIMD scan stores.

## Control Flow

Relevance marking starts with loop PHIs and statements, then repeatedly pops `stmt_vec_info` entries from a worklist.  `vect_stmt_relevant_p` seeds the worklist from control statements, memory side effects, and out-of-loop uses.  `process_use` walks each SSA use, resolves its defining statement with `vect_is_simple_use`, adjusts relevance across outer/inner loop boundaries, special-cases reductions and induction backedges, and pushes newly relevant definitions.

Memory analysis flows through `get_load_store_type`.  It first checks SLP permutations, grouping metadata, strided flags, explicit gather/scatter annotations, negative steps, invariance, load/store-lanes support, and elementwise fallbacks.  It then tries gather/scatter as a last resort for strided or grouped access, computes alignment and misalignment, handles grouped overrun and peeling-for-gaps requirements, and enforces restrictions for partial vectors, early breaks, speculative reads, variable vector factors, and BB vectorization.

Call vectorization follows a two-phase pattern used throughout the chunk.  With `cost_vec` non-null, functions validate legality, set `SLP_TREE_TYPE`, record costs, update invariant SLP child vector types, and record required loop masks or lengths.  With `cost_vec` null, the same functions emit vector GIMPLE before `gsi` and push generated definitions into the SLP node.

`vectorizable_simd_clone_call` has an extra selection phase: it scans available `cgraph_node::simd_clones`, scores candidates by call count, inbranch use, target usability, argument compatibility, masks, linear/uniform arguments, and alignment, then saves the selected clone data for transformation.

Conversions branch by vector element-count relationship: `NONE`, `WIDEN`, `NARROW_SRC`, or `NARROW_DST`.  They query target support for direct, indirect, widening, half-widening, and narrowing operations; emit multi-step conversion sequences when necessary; and disable partial vectors for even/odd widening operations that mix lanes.

Generic operation vectorization rejects statement classes handled elsewhere, normalizes pointer arithmetic to arithmetic vector ops, checks optab support or word-mode emulation, records conditional mask/length requirements for trapping operations and reductions, and emits either normal vector assignments, conditional internal calls, or scalar-word lowered sequences for emulated integral vectors.

The visible `check_scan_store` control flow validates the OpenMP lowering pattern for inclusive/exclusive `inscan` reductions.  It accepts initializer stores into the per-loop `scan_map`, then pattern-matches combiner stores by chasing SSA uses, peer stores, loads from expected OpenMP SIMD arrays, commutative binary operations, alias compatibility, and target optab support.

## State and Data Mutation

- Statement metadata is updated through `STMT_VINFO_RELEVANT`, `STMT_VINFO_LIVE_P`, `STMT_VINFO_DEF_TYPE`, `STMT_VINFO_GATHER_SCATTER_P`, `STMT_VINFO_SIMD_LANE_ACCESS_P`, `STMT_VINFO_DR_INFO`, and pattern-related links.
- Loop metadata is mutated through `LOOP_VINFO_ALTERNATE_DEFS`, `LOOP_VINFO_CAN_USE_PARTIAL_VECTORS_P`, `LOOP_VINFO_MUST_USE_PARTIAL_VECTORS_P`, `LOOP_VINFO_PEELING_FOR_GAPS`, `LOOP_VINFO_MAX_SPEC_READ_AMOUNT`, `LOOP_VINFO_MASKS`, `LOOP_VINFO_LENS`, `scalar_cond_masked_set`, `vec_cond_masked_set`, and `scan_map`.
- SLP nodes receive vectorization classifications in `SLP_TREE_TYPE`, vector definitions in `SLP_TREE_VEC_DEFS`/`push_vec_def`, gather/scatter fields such as `SLP_TREE_GS_SCALE` and `SLP_TREE_GS_BASE`, saved SIMD clone data, and sometimes modified load permutations.
- Code generation creates new SSA names, temporaries, vector constants, `VIEW_CONVERT_EXPR`s, `VEC_PERM_EXPR`s, internal calls, target builtin calls, PHIs for linear SIMD clone arguments, and virtual SSA updates for inserted memory operations.
- `ensure_base_align` can increase symbol or declaration alignment and clears `dr_info->base_misaligned`.
- `vect_finish_stmt_generation` may update virtual operands when inserting memory-affecting statements before an existing statement with a visible VUSE/VDEF.

## Dependencies

This chunk depends heavily on GCC tree/GIMPLE infrastructure, loop and SLP vectorizer metadata, data-reference analysis, scalar evolution, optabs, internal functions, target vector hooks, alias analysis, and dump diagnostics.  Important external helpers and hooks include `vect_is_simple_use`, `vect_get_slp_defs`, `vect_transform_slp_perm_load`, `vect_supportable_dr_alignment`, `vect_gather_scatter_fn_p`, `direct_internal_fn_supported_p`, `supportable_*_operation`, `targetm.vectorize.*`, `targetm.simd_clone.usable`, `can_vec_perm_const_p`, `can_implement_p`, and `gimple_build_*`.

The code assumes analysis from earlier vectorizer phases has populated statement info, SLP trees, data references, reduction markers, grouped-access chains, mask/length policy, vectorization factor, and SIMD lane/OpenMP attributes.

## Risks and Edge Cases

- `get_load_store_type` is a high-risk decision point: small changes can affect legality for gaps, partial vectors, negative steps, speculative early-break reads, grouped SLP permutations, gather/scatter fallback, and alignment correctness.
- Several paths intentionally reject variable vector factors, elementwise fallback, BB vectorization gaps, outer-loop peeling, or load permutations to avoid incorrect memory access or unsupported code generation.
- Partial-vector support is mutable and global to the loop; one unsupported operation clears `LOOP_VINFO_CAN_USE_PARTIAL_VECTORS_P`, while other cases force `LOOP_VINFO_MUST_USE_PARTIAL_VECTORS_P`.
- Virtual SSA repair in `vect_finish_stmt_generation` is local and opportunistic.  SIMD clone paths explicitly set `any_known_not_updated_vssa` when later renaming may be needed.
- SIMD clone selection has many ABI-sensitive cases: inbranch masks, scalar integer masks, vector masks, uniform arguments, linear arguments, aggregate returns, safelen restrictions, and masked-call offsets.
- Conversion support is target-sensitive and contains special handling for integer/floating narrowing and widening.  Incorrect range or intermediate-type reasoning could silently change values.
- Emulated vector operation lowering only supports a constrained subset of integral operations and has custom cost adjustments that may not match final code cost precisely.
- OpenMP scan-store validation relies on exact GIMPLE patterns produced by lowering and later optimization.  It rejects many variants and can fail if SSA-use shape, attributes, aliases, or permutation support differ.

## Unresolved Cross-Chunk References

- The chunk declares and uses `permute_vec_elements` but its definition is outside this line range.
- The chunk stops inside `check_scan_store`; the final success/failure structure and `vectorizable_scan_store` transformation are outside the requested range.
- Store and load vectorization entry points that consume `get_load_store_type`, `vect_check_store_rhs`, `check_scan_store`, gather/scatter builders, pointer increment helpers, and alias helpers continue after this chunk.
- Many legality helpers, SLP utilities, data-reference structures, mask/length utilities, and target hooks are defined in other GCC vectorizer files or headers.
