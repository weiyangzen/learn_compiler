# Research: sources/gcc/gcc/tree-vect-stmts.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_af333abd98b2_0001: lines 1-7830
- chunk_c6dabb80953b_0002: lines 7831-14903

## Synthesized Findings

### chunk_af333abd98b2_0001 lines 1-7830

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


### chunk_c6dabb80953b_0002 lines 7831-14903

# Chunk Research: chunk_c6dabb80953b_0002

Source path: `sources/gcc/gcc/tree-vect-stmts.cc`
Line range: 7831-14903

## Scope

This chunk is the back half of GCC's tree vectorizer statement support. It starts inside the OpenMP SIMD scan-store support and then covers the major memory-statement transformers (`vectorizable_store` and `vectorizable_load`), vector comparisons and conditional expressions, early-exit vectorization, statement analysis/transform dispatch, vector type selection, operand classification, widening/narrowing support checks, indirect conversion support, and helper generation for while masks and length values.

## APIs and Entry Points

- `vectorizable_scan_store(vec_info *, stmt_vec_info, slp_tree, gimple_stmt_iterator *)`: transform-only helper for OMP SIMD inclusive/exclusive scan stores after prior validation by `check_scan_store`.
- `vectorizable_store(vec_info *, stmt_vec_info, gimple_stmt_iterator *, slp_tree, stmt_vector_for_cost *)`: analyze/cost or transform stores, including normal contiguous stores, load/store-lanes, elementwise and strided SLP stores, gather/scatter stores, masked stores, length-based partial stores, and scan stores.
- `vect_gen_perm_mask_any` and `vect_gen_perm_mask_checked`: build `VECTOR_CST` permutation masks, with the checked form asserting target support via `can_vec_perm_const_p`.
- `permute_vec_elements`: emit a `VEC_PERM_EXPR` for two vector operands and return the resulting SSA name.
- `hoist_defs_of_uses`: copies simple single-level SSA definitions before a statement, used when hoisting invariant loads out of a loop.
- `vectorizable_load(vec_info *, stmt_vec_info, gimple_stmt_iterator *, slp_tree, stmt_vector_for_cost *)`: analyze/cost or transform loads. It handles invariant loads, grouped/interleaved loads, SLP load permutations, load-lanes, gather/scatter, masked/length-based loads, explicit realignment, reverse accesses, partial-gap loads, and zeroing inactive lanes.
- `vect_is_simple_cond`: validates a condition operand for vectorization and determines the comparison vector type and operand def types.
- `vectorizable_condition`: analyze/cost or transform `COND_EXPR`, including boolean-mask conditions and `EXTRACT_LAST_REDUCTION` folds.
- `vectorizable_comparison_1` and `vectorizable_comparison`: validate and emit vector comparison masks, with boolean-vector comparisons lowered to bitwise forms when appropriate.
- `supports_vector_compare_and_branch`, `vect_compute_type_for_early_break_scalar_iv`, and `vectorizable_early_exit`: validate and transform loop early exits backed by vector compare-and-branch support, loop masks, loop lengths, and scalar IV type selection.
- `can_vectorize_live_stmts`, `vect_analyze_stmt`, and `vect_transform_stmt`: the local dispatcher layer that selects the appropriate `vectorizable_*` implementation during analysis and transform, and handles live-lane extraction after vectorization.
- `vect_remove_stores`: removes every scalar store in a grouped store chain from `vec_info`.
- `get_related_vectype_for_scalar_type`, `get_vectype_for_scalar_type`, `get_mask_type_for_scalar_type`, `get_same_sized_vectype`, and `vect_chooses_same_modes_p`: vector type selection and compatibility helpers.
- `vect_is_simple_use` overloads and `vect_maybe_update_slp_op_vectype`: classify scalar/SLP operands as constant, external, internal, reduction, induction, recurrence, condition, etc., and propagate vector types to non-internal SLP children.
- `supportable_widening_operation`, `supportable_narrowing_operation`, and `supportable_indirect_convert_operation`: target-support queries for vector conversions and widening/narrowing operations, including multi-step conversion paths.
- `vect_gen_while`, `vect_gen_while_not`, `vect_get_vector_types_for_stmt`, and `vect_gen_len`: utility generation for loop masks, statement vector types, and length values.

## Control Flow

`vectorizable_store` first rejects irrelevant/non-internal statements during costing, verifies that the statement is a memory store or internal store IFN, checks scalar masks for internal masked store calls, gets the store RHS/vector type, and asks `get_load_store_type` for access classification during analysis. It branches by memory access type. Scan stores with `STMT_VINFO_SIMD_LANE_ACCESS_P >= 3` are costed specially and transformed by `vectorizable_scan_store`. `VMAT_ELEMENTWISE` and `VMAT_STRIDED_SLP` create a scalar/vector extraction store sequence driven by a new loop IV. `VMAT_LOAD_STORE_LANES` materializes a temporary vector array and emits `IFN_STORE_LANES`, `IFN_MASK_STORE_LANES`, or `IFN_MASK_LEN_STORE_LANES`. Gather/scatter stores choose among IFN scatter, legacy builtin scatter, and emulated scalar stores. Contiguous/reverse stores emit either direct vector `MEM_REF`, masked store, length store, or mask+length store, with reverse accesses inserting a permutation first.

`vectorizable_load` mirrors the store control flow but is more complex because it produces vector defs. It validates load shape, mask and else operands for internal loads, grouped access constraints, movement support, and partial-vector requirements. `VMAT_INVARIANT` may hoist loads to the preheader if dependence, early-break, and local-use constraints allow it; otherwise it broadcasts in the loop. Elementwise/strided SLP loads create a new IV, issue scalar or narrower vector loads, construct vectors, and optionally apply SLP load permutations. Grouped loads and SLP load permutations determine a first data reference, group gaps, and possible widened load counts. Load-lanes use vector arrays and `IFN_LOAD_LANES` variants. Gather/scatter uses IFN, legacy builtin, or emulated scalar gather paths, then optionally `VIEW_CONVERT_EXPR`s back to the original vectype and applies SLP permutations. Normal contiguous loads manage pointer creation, optional explicit realignment, masked/length loads, gap avoidance for over-read risks, reverse permutation, and final SLP def publication.

`vectorizable_condition` performs an analyze pass that verifies `COND_EXPR`, condition operands, result operands, vector mask type, optab support, reduction constraints, SLP invariant type propagation, and partial-vector restrictions. The transform pass builds vector compare operands, optionally rewrites boolean-vector comparisons as bit operations, reuses loop masks when profitable, handles `EXTRACT_LAST_REDUCTION` with `IFN_FOLD_EXTRACT_LAST` or `IFN_LEN_FOLD_EXTRACT_LAST`, and otherwise emits `VEC_COND_EXPR`.

`vectorizable_early_exit` validates a `gcond` marked as `vect_condition_def`, checks vector compare-and-branch target support, verifies the comparison through `vectorizable_comparison_1`, records loop masks or lengths for partial vectors, and computes an early-break scalar IV type. During transform, it reuses SLP vector comparison defs, optionally flips branch sense, masks or length-masks each vector condition, reduces multiple masks with `BIT_IOR_EXPR` or final `IFN_VEC_TRUNC_ADD_HIGH`, and rewrites the original scalar condition into `new_temp != zero`.

`vect_analyze_stmt` is the analysis dispatcher. It checks relevance/liveness, definition-type invariants, temporarily clears `STMT_VINFO_VECTYPE`, then tries call, SIMD clone, conversion, operation, assignment, load, store, shift, condition, comparison, BB phi, lane-reducing, reduction, induction, loop-closed phi, recurrence, and early-exit handlers. It then validates live statements unless the SLP node is a non-permuted load/store-lanes case. `vect_transform_stmt` dispatches from the previously assigned `SLP_TREE_TYPE`, calls the matching transformer, and post-processes live lanes for non-store nodes.

## State and Data Structures

- `vec_info`, `loop_vec_info`, and `bb_vec_info` carry region-wide vectorization state such as chosen vector mode, used vector modes, vectorization factor, loop masks, loop lengths, early-break metadata, scalar condition mask sets, and flags such as `any_known_not_updated_vssa` and `LOOP_VINFO_HAS_MASK_STORE`.
- `stmt_vec_info` stores scalar statement metadata: definition kind, relevance/liveness, vector type, data reference info, grouped access metadata, SIMD lane access kind, reduction metadata, and the statement to vectorize after pattern replacement.
- `slp_tree` is central in this chunk. It supplies `SLP_TREE_VECTYPE`, lane count, scalar statements, children, vector definitions, load permutations, gather/scatter scale, reduction index, node type, and per-node `vect_load_store_data`.
- `vect_load_store_data` records memory access classification from analysis to transform: `memory_access_type`, alignment scheme, misalignment, pointer offset, chosen load/store type, load-lanes IFN, gather/scatter IFN or decl, supported offset vectype/scale, strided offset vectype, else values, SLP permutation counts, and chosen alternate load/store type.
- Memory/data-reference state comes from `dr_vec_info`, `data_reference`, `DR_*` macros, `vect_dr_behavior`, alias pointer types, base addresses, initial offsets, steps, group sizes, gaps, and alignment.
- Transform code creates and wires GIMPLE state through SSA names, temporary variables, vector arrays, `MEM_REF`s, internal IFN calls, VEC operations, inserted statements via `vect_finish_stmt_generation`, and occasional replacement/removal of original scalar statements.
- Costing state uses `stmt_vector_for_cost`, `record_stmt_cost`, `vect_get_load_cost`, `vect_get_store_cost`, and `vect_model_simple_cost`; costing often stores analysis decisions back into `slp_node->data` and `SLP_TREE_TYPE`.

## Dependencies

This chunk depends heavily on helper definitions from earlier chunks of the same file, including `check_scan_store`, `scan_store_can_perm_p`, `vect_get_data_ptr_increment`, `vect_get_vec_defs`, `vect_get_slp_defs`, `vect_check_store_rhs`, `vect_check_scalar_mask`, `get_load_store_type`, `check_load_store_for_partial_vectors`, `ensure_base_align`, `vect_get_gather_scatter_ops`, `vect_get_strided_load_store_ops`, `vect_create_data_ref_ptr`, `bump_vector_ptr`, `prepare_vec_mask`, `vect_get_loop_mask`, `vect_get_loop_len`, `vect_build_one_gather_load_call`, `vect_build_one_scatter_store_call`, `create_vector_array`, `read_vector_array`, `write_vector_array`, and `vect_clobber_variable`.

It also calls vectorization modules outside this chunk, including `vectorizable_call`, `vectorizable_simd_clone_call`, `vectorizable_conversion`, `vectorizable_operation`, `vectorizable_assignment`, `vectorizable_shift`, `vectorizable_phi`, `vectorizable_lane_reducing`, `vectorizable_reduction`, `vectorizable_induction`, `vectorizable_lc_phi`, `vectorizable_recurr`, `vectorizable_live_operation`, `vect_transform_reduction`, `vect_transform_cycle_phi`, `vect_transform_lc_phi`, and `vectorizable_slp_permutation`.

Compiler infrastructure dependencies include GIMPLE builders and iterators, SSA utilities, tree/type builders, data-reference analysis, loop utilities, optabs, internal functions, target hooks, machine modes, vector permutation support, alias/alignment APIs, dump/diagnostic support, and lang hooks for mode-to-type lookup.

## Risks and Edge Cases

- The store/load transformers use the same function for analysis and transform, guarded by `cost_vec`. Several branches deliberately mutate `slp_node->data`, `SLP_TREE_TYPE`, loop mask/length records, or used vector modes during analysis. Any mismatch between analysis-time choices and transform-time assumptions can assert or emit invalid GIMPLE.
- Masked and length-based partial vector paths are mutually exclusive during transform, enforced by assertions. Analysis can see both, so changes must preserve this distinction.
- Over-read handling for grouped contiguous loads is delicate. The code may shrink the final load type, rely on peeling for gaps, or create zero-filled constructors. Incorrect gap, alignment, or `remain` reasoning can introduce invalid memory reads.
- Explicit realignment has separate optimized and non-optimized paths and uses preheader setup, PHI updates, and target alignment constants. The comments mark several assumptions with `???`.
- Gather/scatter support splits across IFN, legacy x86 builtins, and emulation. Offset-vector lane-count mismatches trigger permutations, mask unpacking, or unreachable paths. Variable-length vectors and unsupported masked emulation are explicitly restricted.
- Boolean vector handling avoids normal comparisons in several paths because mask representations can differ from scalar booleans. Misclassifying boolean vector types can produce wrong masks or unsupported optabs.
- Invariant load hoisting is constrained by early-break validity and a shallow `hoist_defs_of_uses` dependency copy. More complex local def-use webs are rejected rather than recursively moved.
- `EXTRACT_LAST_REDUCTION` and early-exit transforms rewrite control or original statements and rely on uses being limited to PHIs or already-vectorized SLP roots. These paths are high risk for dominance and branch-sense regressions.
- `vect_compute_type_for_early_break_scalar_iv` must find an integer type wide enough for niters, with extra width under peeling-for-alignment. Targets without such scalar modes reject early-exit vectorization.
- Some costing code uses conservative scalar-load/store estimates or comments about avoiding ICEs. Cost-model changes can affect profitability and target behavior even if generated code remains valid.
- `vect_get_vector_types_for_stmt` rejects vector-typed scalar statements and requires compatible vector subpart multiples between the statement vectype and smallest scalar-type vectype. This is a common failure point for unusual scalar types, masks, and BB group sizes.

## Unresolved Cross-Chunk References

- The beginning of scan-store validation is outside this chunk. `vectorizable_scan_store` assumes `check_scan_store` and `scan_store_can_perm_p` have already proven the scan kind, initializer, permutation sequence, and vector width constraints.
- The representation and lifetime rules for `vect_load_store_data` are partly established earlier by `get_load_store_type`, `vect_supportable_dr_alignment`, and related access-classification helpers.
- The exact semantics of `STMT_VINFO_SIMD_LANE_ACCESS_P` values 3 and 4 are inferred here from scan-store and exclusive-scan behavior, but their assignment and validation occur earlier.
- SLP permutation generation is delegated to `vect_transform_slp_perm_load` and SLP construction code outside this chunk. This chunk assumes recorded `ls.n_perms`, `ls.n_loads`, and load-permutation metadata are consistent.
- Live-lane extraction, reductions, inductions, recurrences, phi handling, and scalar epilogue behavior are called from this dispatcher but implemented outside the requested range.
- Target-support predicates such as `can_vec_mask_load_store_p`, `get_len_load_store_mode`, `direct_internal_fn_supported_p`, `supportable_convert_operation`, and optab handlers determine many accepted/rejected cases; their backend-specific behavior is outside this file.
- The final per-file report should merge this chunk with earlier `tree-vect-stmts.cc` chunks to explain how statement relevance, data-reference classification, and pattern analysis feed the transform functions summarized here.

