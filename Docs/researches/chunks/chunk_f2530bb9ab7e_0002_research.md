# Chunk Research: chunk_f2530bb9ab7e_0002

Source path: `sources/gcc/gcc/tree-vect-slp.cc`  
Line range: 7930-12443

## Scope Notes

This chunk covers the later half of GCC's SLP vectorizer implementation in `tree-vect-slp.cc`. It starts inside `vect_optimize_slp_pass::materialize`, after layout choices have already been computed, and continues through SLP permutation materialization, BB vectorization analysis and profitability, constant/external vector construction, permutation/load transform helpers, SLP node scheduling, SCC handling for PHI cycles, and final scalar cleanup after scheduling.

The requested range is not a self-contained subsystem: it depends heavily on SLP tree construction, operand discovery, load-permutation lowering, layout-cost computation, and `vect_transform_stmt` implementations from earlier/later vectorizer files. Within this chunk, the main responsibilities are deciding whether analyzed SLP graphs remain legal/profitable, preparing them for code generation, and emitting or replacing GIMPLE statements for loop and basic-block SLP.

## APIs And Entry Points

Externally visible or cross-file-facing functions in this chunk include:

- `vect_optimize_slp(vec_info *vinfo)`: runs the layout/permutation optimization pass and reapplies SLP-node CSE after materialization.
- `vect_gather_slp_loads(vec_info *vinfo)`: fills each `slp_instance`'s reachable load list.
- `vect_make_slp_decision(loop_vec_info loop_vinfo)`: decides whether loop SLP should proceed and computes `LOOP_VINFO_VECT_FACTOR`.
- `_bb_vec_info::_bb_vec_info(...)` and `_bb_vec_info::~_bb_vec_info()`: initialize and tear down BB-vectorization state for a region.
- `vect_slp_analyze_operations(vec_info *vinfo)`: validates operations in analyzed SLP instances, handles BB-instance pruning, records costs, and removes unsupported instances.
- `vect_slp_if_converted_bb(basic_block bb, loop_p orig_loop)`: vectorizes a single if-converted loop body block.
- `vect_slp_function(function *fun)`: top-level BB SLP vectorizer over a function, splitting RPO into analyzable regions.
- `duplicate_and_interleave(...)`: builds variable-length vectors by duplicating scalar pieces and interleaving with `VEC_PERM_EXPR`.
- `vect_get_slp_scalar_def`, `vect_get_slp_vect_def`, `vect_get_slp_defs`: accessors for scalar/vector definitions attached to SLP nodes.
- `vect_transform_slp_perm_load(...)`: analyzes or emits vector permutations for permuted load groups.
- `vectorizable_slp_permutation(...)`: analyzes or emits general SLP lane permutations and records permutation costs.
- `vectorize_slp_instance_root_stmt(...)`: replaces special SLP roots such as vector constructors, BB reductions, and early-exit conditions.
- `vect_schedule_slp(vec_info *vinfo, const vec<slp_instance> &slp_instances)`: schedules and emits vector code for SLP instances, then removes now-vectorized scalar stores/calls.

Important static helpers in this chunk include `remove_redundant_permutations`, `decide_masked_load_lanes`, `legitimize`, `vect_cse_slp_nodes`, `vect_update_slp_vf_for_node`, `vect_slp_convert_to_external`, `vect_prologue_cost_for_slp`, `vect_bb_slp_mark_live_stmts`, `vectorizable_bb_reduc_epilogue`, `vect_bb_partition_graph`, `vect_bb_slp_scalar_cost`, `vect_bb_vectorization_profitable_p`, `vect_slp_check_for_roots`, `vect_fixup_store_groups_with_patterns`, `vect_slp_analyze_bb_1`, `vect_slp_region`, `vect_create_constant_vectors`, `vect_transform_slp_perm_load_1`, `vect_add_slp_permutation`, `vectorizable_slp_permutation_1`, `vect_schedule_slp_node`, `vect_remove_slp_scalar_calls`, and `vect_schedule_scc`.

## Layout Optimization Tail

The opening lines finish `vect_optimize_slp_pass::materialize`. For each partitioned node, the chosen layout is applied to scalar statements and to either lane permutations or load permutations. If a node is a permute, the pass first tries to absorb input layouts into the lane permutation with `change_vec_perm_layout` and `vectorizable_slp_permutation_1`; if supported, it copies the temporary permutation back and marks the node as fully folded. If the target cannot support the absorbed permutation, it rewrites the lane permutation by forcing inputs and output to the chosen layout. For non-permute nodes, only `SLP_TREE_LOAD_PERMUTATION` is permuted.

After materialization, `remove_redundant_permutations` elides load permutations that are no longer needed. BB SLP allows any contiguous subchain of an interleaving chain and releases the permutation when `DR_GROUP_NEXT_ELEMENT` and `DR_GROUP_GAP` prove the chain is direct. Loop SLP is stricter: for non-grouped single-element contiguous loads it removes the permutation only when the VF is 1 or the SLP node has one lane; for grouped access it additionally checks `DR_GROUP_SIZE` and `DR_GROUP_GAP`.

`dump` prints chosen permutation layouts, partition nodes, edge direction between partitions, and per-layout costs. It depends on the partition graph and cost state built before this chunk.

`decide_masked_load_lanes` detects a narrow masked-load-lanes pattern after rebuilding the SLP graph. It requires a grouped `IFN_MASK_LOAD`, non-strided positive-step access, target support from `vect_load_lanes_supported`, a uniform mask represented as a one-child splat permute, and all consumers to be one-lane permutes. When matched, it sets `ldst_lanes` on the load and consumers, replaces the splat mask child with the underlying mask node, increments the new mask refcount, and frees the old mask node.

`legitimize` is a fallback for cases where layout zero is not valid. It attempts to choose a single nonzero layout for every partition if all selected or deferred partitions are compatible. If successful it returns `false`, causing `run` to skip forward/backward propagation and consider the single-layout configuration final. The comment notes that disconnected components could in principle choose distinct single layouts, but this chunk does not implement that.

`vect_optimize_slp_pass::run` sequences graph build, partition creation, layout selection, optional legitimize/propagation/dump/materialize, cleanup of `m_perms`, graph rebuild for masked-load-lanes detection, and final graph free. It then returns to `vect_optimize_slp`, which CSEs nodes again by identical scalar-statement vectors.

## Loop SLP Decision And BB VInfo State

`vect_update_slp_vf_for_node` recursively visits internal SLP nodes and forces the loop VF to a common multiple of each node's `calculate_unrolling_factor(node->max_nunits, SLP_TREE_LANES(node))`. It deliberately skips constants/externals except when they feed a permute or `ldst_lanes` node, where child lane counts can constrain the VF.

`vect_make_slp_decision` applies that helper to all loop SLP instances, stores the result in `LOOP_VINFO_VECT_FACTOR`, and returns true only if at least one instance root has a vector type with more than one subpart. This avoids choosing SLP-only vectorization when all roots lowered to vector-of-one forms.

`_bb_vec_info` construction records the BB region, sets GIMPLE UIDs to mark statements inside the region, adds PHIs for non-entry blocks, skips debug statements, and stores all other statements in the `vec_info`. The destructor resets UIDs to `-1`, releases root vectors, and releases the root list.

## Operation Analysis And Externalization

`vect_slp_analyze_node_operations_1` handles two operation classes. Pure SLP permute nodes are checked with `vectorizable_slp_permutation`, then each live scalar lane is checked with `vectorizable_live_operation`; successful permutes get `SLP_TREE_TYPE(node) = permute_info_type`. Non-permute nodes delegate to `vect_analyze_stmt`.

`vect_slp_can_convert_to_external` verifies whether an internal node's scalar statements can instead be treated as external scalar operands. It requires non-null statements whose BBs are either all the same or totally ordered by dominance. For more than two BBs it relies on BB index order as a candidate total order, with a comment noting that this is an approximation.

`vect_slp_convert_to_external` is a BB-SLP-only fallback. It refuses to externalize the instance root, pattern statements, vector boolean masks, missing scalar statements, and nodes whose scalar defs cannot be dominance-ordered. On success it changes `SLP_TREE_DEF_TYPE` to `vect_external_def`, clears `SLP_TREE_VECTYPE`, grows `SLP_TREE_SCALAR_OPS`, releases load permutations, and fills operands from the original scalar LHS values. Children are left attached because other structures can still reference them.

`vect_prologue_cost_for_slp` costs generation of constant or invariant vectors. It recognizes existing vectors as free, charges constants as `vector_load`, uniform invariants as `scalar_to_vec`, and mixed invariants as `vec_construct`. For fixed vectors whose number of units is not a multiple of the SLP group size, it hashes operand slices so repeated vectors are charged once.

`vect_slp_analyze_node_operations` recursively analyzes child operations before the node itself, rejects cyclic `vect_uninitialized_def` references, rejects all-constant op nodes without scalar statements because insertion placement is unclear, rolls back visited and cost state on failure, costs referenced invariant/constant children only after referrers have fixed vector types, and finally tries `vect_slp_convert_to_external` before failing a BB SLP subtree.

`vect_slp_analyze_operations` iterates SLP instances. For loop vectorization, a bad instance is fatal and returns false. For BB vectorization, unsupported instances are removed, node analysis state is reset, and instance memory is freed. It also enforces special root requirements: constructor roots must stay internal and have a compatible vector type; BB reduction roots need `vectorizable_bb_reduc_epilogue`; `gcond` roots need `vectorizable_early_exit`. After successful analysis it prunes root instances whose scalar root statements are covered by other SLP instances.

## BB Live Lanes, Partitioning, And Profitability

`vect_bb_slp_mark_live_stmts` identifies lanes whose scalar values are used outside the pure SLP-covered region. It checks original statements, skips pattern non-roots and statements whose scalar code must survive for external leaves, scans immediate uses, and requires the node's last scalar statement to dominate all live uses before marking `STMT_VINFO_LIVE_P`. It verifies codegen support and costs through `vectorizable_live_operation`. The wrapper marks explicit instance roots live and walks every BB SLP instance.

`vectorizable_bb_reduc_epilogue` validates a BB reduction root. It normalizes `MINUS_EXPR` to `PLUS_EXPR`, requires a direct internal reduction function supported for the root vector type, requires scalar LHS compatibility, and records an approximate horizontal reduction cost: log2 vector ops, log2 permutes, one extract, plus scalar costs for remaining defs.

`vect_bb_partition_graph` groups overlapping BB SLP instances into independently costable subgraphs. It maps both scalar statements and SLP nodes to instance leaders, uses a union-find-like leader chain via `get_ultimate_leader`, and fills each leader's `subgraph_entries`. The recursive worker stops at previously-seen SLP nodes and only follows internal-def children.

`vect_bb_slp_scalar_cost` computes scalar-side cost for a worklist of statements, walking SSA use-def edges through `slp_oprnds`. It skips non-pure SLP statements, preserves feeding scalar defs for live statements that are not vectorized, distinguishes scalar loads/stores from scalar statements, and marks GIMPLE visited bits to avoid duplicate scalar cost. A disabled checking assert notes that graph partitioning is not currently guaranteed to assign every covered scalar statement to exactly one subgraph.

`vect_bb_vectorization_profitable_p` compares scalar and vector costs for a subgraph. It builds scalar and vector cost vectors, sorts costs by containing loop number, evaluates each loop portion with target `vector_costs`, and rejects the subgraph when vector inside plus outside cost exceeds scalar cost. Equal cost favors vectorization. If vector costs remain unmatched after scalar parts are consumed, profitability fails. It delays clearing visited flags for profitable if-converted loop bodies so later logic can detect remaining unvectorized conditional code.

## BB Root Discovery And Region Analysis

`vect_slp_check_for_roots` scans BB statements for extra BB SLP roots beyond grouped stores:

- Vector `CONSTRUCTOR` assignments become `slp_inst_kind_ctor` roots when all constructor elements are SSA names defined in the region, the constructor is non-uniform, and it is not a nested vector constructor.
- `BIT_INSERT_EXPR` chains become constructor roots when a full constant-length vector is assembled from unique lane inserts. The search starts from lane zero, walks use chains forward and def chains backward, records lane definitions in a bitmap, sorts by lane index, and records all lane-def statements.
- Scalar associative or subtraction chains can become `slp_inst_kind_bb_reduc` roots when the chain can be linearized, has a supported reduction internal function, avoids fold-left reductions, contains at least two internal defs after pruning/remain handling, and has an even number of lanes for all-or-nothing SLP discovery.

`vect_fixup_store_groups_with_patterns` rewrites grouped-store chains to use pattern statements after pattern recognition. It updates first-element, group size, gap, and next links so later SLP analysis sees the pattern form.

`vect_slp_analyze_bb_1` is the core BB-region analysis pipeline. It performs data-reference and data-access analysis, root discovery, early exit when there are no grouped stores or roots, pattern recognition, store-group pattern fixup, SLP tree analysis, SLP optimization, load gathering, base-alignment recording, per-instance alignment/dependence checks, relevance marking, operation analysis, vectorized-statement marking, live-lane marking, and graph partitioning. Failures before vector-size-dependent work set `fatal = true`; later failures keep `fatal = false` so other vector modes can be tried.

`vect_slp_region` drives vector-mode retries. It builds a fresh `_bb_vec_info` per attempt, shares and checks data references across attempts, calls `vect_slp_analyze_bb_1`, filters each subgraph through the profitability model and `dbg_cnt(vect_slp)`, handles if-converted loop bodies by rejecting profitable subgraphs if nonvectorized `COND_EXPR` scalar code remains under a non-unlimited cost model, schedules profitable subgraphs with `vect_schedule_slp`, inserts invariant pattern definitions at region entry, skips equivalent vector modes via `vect_chooses_same_modes_p`, and retries larger target modes until vectorization succeeds, modes are exhausted, autodetection fails, or analysis is fatal.

`vect_slp_bbs` gathers data references and statement count for a vectorization region, assigning data-reference group ids that break at non-data-reference statements and at BB boundaries. `vect_slp_function` constructs regions in reverse postorder, splitting at dominance boundaries, loop exits, dont-vectorize loop entries, returns-twice calls at region starts, and control-altering definitions at BB ends. `vect_slp_if_converted_bb` is a single-BB wrapper used for if-converted loop bodies.

## Constant And External Vector Construction

`duplicate_and_interleave` builds variable-length vectors when simple vector constructors are not sufficient. It asks `can_duplicate_and_interleave_p` for a suitable integer vector type and two permute masks, builds partial vectors from the original elements, view-converts them to integer pieces, duplicates each piece, then performs a tree of `VEC_PERM_EXPR`s while avoiding redundant high results when the vector length makes them identical. Final pieces are view-converted back to the requested vector type and repeated into `results`.

`vect_create_constant_vectors` creates `SLP_TREE_VEC_DEFS` for constant and external operand nodes. It handles fixed and variable vector lengths, repeated scalar operands under unrolling, uniform splats, all-constant vector builders, mixed invariant constructors, and `duplicate_and_interleave` fallback. It also converts operand types for vector boolean and non-boolean vector elements, emits temporary conversion statements into `ctor_seq`, computes safe insertion points for BB-region operands via `get_later_stmt`, inserts sequences after PHIs, after ordinary statements, on fallthrough edges for throwing/block-ending defs, or at region entry, and finally reverses the locally-built vectors into SLP order and replicates them to the required number of vectors.

The simple accessors `vect_get_slp_scalar_def`, `vect_get_slp_vect_def`, and both `vect_get_slp_defs` overloads expose scalar LHS values and vector definitions to codegen helpers.

## Load Permutations And Lane Permutations

`vect_transform_slp_perm_load_1` analyzes or emits permutations for permuted load groups. It derives the data-reference group size from grouped access metadata or from the maximum load-permutation index for non-grouped loads, determines whether masks repeat over whole SLP groups, and otherwise requires constant vector length and constant VF. It builds permute masks, tracks used input lanes and optionally used vector defs, checks target support with `can_vec_perm_const_p`, emits `VEC_PERM_EXPR` statements with `vect_finish_stmt_generation`, stores produced defs in `SLP_TREE_VEC_DEFS`, counts permutes and loads for costing, and can DCE unused load-chain definitions by removing simple `VIEW_CONVERT_EXPR`/`CONSTRUCTOR` chains.

`vect_add_slp_permutation` emits one general SLP permutation result. It normalizes mismatched vector types with `VIEW_CONVERT_EXPR`, emits a real `VEC_PERM_EXPR` when a mask is present, or handles identity selections/copies when no mask is needed. Identity cases include extracting a subvector with `BIT_FIELD_REF`, concatenating two defs with a constructor when the output has twice as many subparts, and copying the selected def. The new vector def is pushed into the node.

`vectorizable_slp_permutation_1` is the central legality and codegen routine for `SLP_TREE_LANE_PERMUTATION`. It first forces compatible child vector types, recognizes pre-existing external vectors, pack cases, unpack factors, repeating masks for loop vectorization, and variable-length constraints. It supports a special `ldst_lanes` forwarding mode that simply selects vector defs from a load-lanes child and charges zero cost. For ordinary permutations it translates `{child, scalar-lane}` pairs into `{child, vector-index, lane}` selections, prints diagnostics, builds permute masks, enforces the two-vector `VEC_PERM_EXPR` limit, checks identity and target support, counts non-identity permutes in analysis mode, and emits definitions through `vect_add_slp_permutation` in transform mode. `vectorizable_slp_permutation` wraps this and records `vec_perm` body costs when analyzing.

## Scheduling And Code Generation

`vect_schedule_slp_node` emits one SLP node after its dependencies have been scheduled. Constant and external nodes are handled by `vect_create_constant_vectors` unless vector defs already exist or no vector type is needed. Internal nodes allocate `SLP_TREE_VEC_DEFS` according to `vect_get_num_copies`. Data-reference nodes schedule loads at the first scalar load and stores at the last scalar store. PHI-like nodes pass `gsi_none`. Other nodes compute an insertion point after the latest child vector def or relevant scalar/external def using dominance; special handling keeps pre-existing vectors within the region boundary, inserts at region start for control-altering defs, forces possibly trapping BB operations into their original BB when needed, and adjusts loop insertion for preheader, fully masked, and length-based loop vectorization. It then delegates actual statement transformation to `vect_transform_stmt`.

`vect_remove_slp_scalar_calls` recursively replaces vectorized scalar calls in loop SLP with zero assignments to their LHS or nops, unlinks virtual defs, and updates SSA def statements. The comment notes that BB vectorization does not do this because not all uses may be vectorized.

`vectorize_slp_instance_root_stmt` handles root rewrites after scheduling:

- Constructor roots replace the original constructor assignment with either a single vector def, possibly view-converted to the root LHS type, or a constructor made from multiple vector defs.
- BB reduction roots collect all vector defs, reduce multiple vectors to one, optionally view-convert signed-overflowing integer reductions to unsigned compute type, call the direct internal reduction function, combine `remain_defs`, convert back to the result type, insert the epilogue before the original root, and rewrite the original assignment RHS.
- `gcond` roots call `vectorizable_early_exit` at the original condition statement and currently require exactly one root.

`vect_schedule_scc` schedules an SLP graph with Tarjan-style DFS metadata. Leaves are scheduled immediately. Singleton internal nodes are scheduled after children. Non-singleton SCCs are iteratively scheduled by allowing PHI nodes to break cycles when at least one child is already generated or null, while non-PHI nodes wait until children outside the SCC are ready. After scheduling an SCC, vector PHI arguments are fixed up: ordinary PHIs get all vector args from the child for each predecessor edge, while first-order recurrences also update associated permute statements and recurrence PHI args.

`vect_schedule_slp` walks requested instances, dumps graphs, schedules each root if not already in the shared SCC map, rewrites special roots, and then performs cleanup. Loop SLP removes scalar calls via `vect_remove_slp_scalar_calls`. For every root, leading scalar statements that are vectorized stores are removed with `vinfo->remove_stmt`; if the root representative was removed, it is nulled to prevent later freeing from touching released stmt info.

## State Mutations

Major state mutated in this chunk includes:

- SLP graph/layout state: `SLP_TREE_SCALAR_STMTS`, `SLP_TREE_LOAD_PERMUTATION`, `SLP_TREE_LANE_PERMUTATION`, `SLP_TREE_CHILDREN`, `SLP_TREE_REF_COUNT`, `SLP_TREE_DEF_TYPE`, `SLP_TREE_VECTYPE`, `SLP_TREE_TYPE`, `SLP_TREE_VEC_DEFS`, `SLP_TREE_SCALAR_OPS`, `SLP_TREE_REPRESENTATIVE`, `node->ldst_lanes`, and SLP node `data`.
- Optimization-pass state: `m_vertices`, `m_leafs`, `m_partitions`, `m_partitioned_nodes`, `m_perms`, `m_slpg`, graph edges, and temporary bitmaps such as `fully_folded`.
- Instance state: `vinfo->slp_instances`, `SLP_INSTANCE_LOADS`, `SLP_INSTANCE_TREE`, `SLP_INSTANCE_ROOT_STMTS`, `SLP_INSTANCE_REMAIN_DEFS`, `instance->cost_vec`, and `instance->subgraph_entries`.
- Loop state: `LOOP_VINFO_VECT_FACTOR` and checks involving fully masked/length vectorization.
- BB state: `_bb_vec_info::bbs`, `nbbs`, `roots`, `grouped_stores`, `datarefs`, `shared`, `vector_mode`, `inv_pattern_def_seq`, and GIMPLE UID markers for region membership.
- Statement metadata: `STMT_VINFO_LIVE_P`, grouped access links (`DR_GROUP_FIRST_ELEMENT`, `DR_GROUP_SIZE`, `DR_GROUP_GAP`, `DR_GROUP_NEXT_ELEMENT`), pattern-related statement links, visited bits on GIMPLE statements, and statement relevance/vectorized markers.
- GIMPLE/SSA IR: new vector constructors, conversions, `VEC_PERM_EXPR`s, PHIs, reduction epilogues, early-exit code, replacement constructor assignments, zero/nop replacements for calls, removal of unused load-chain statements, and removal of original scalar stores.
- Cost state: temporary `stmt_vector_for_cost` vectors, target `vector_costs`, per-loop scalar/vector cost partitions, and target-cost summaries.

## Dependencies

This chunk depends on SLP data structures, graph structures, and macros declared outside the range, including `slp_tree`, `slp_instance`, `vec_info`, `loop_vec_info`, `bb_vec_info`, `stmt_vec_info`, `slpg_*` structures, `SLP_TREE_*` accessors, `STMT_VINFO_*` accessors, `DR_GROUP_*` metadata, `LOOP_VINFO_*` metadata, `PURE_SLP_STMT`, and `vect_location`.

Earlier functions in the same file provide SLP tree construction and discovery (`vect_analyze_slp`, `vect_build_slp_tree*`, `vect_find_first_scalar_stmt_in_slp`, `vect_find_last_scalar_stmt_in_slp`, `vect_mark_slp_stmts_relevant`, `vect_gather_slp_loads` overload, `vect_load_perm_consecutive_p`, `vect_slp_linearize_chain`, `dt_sort_cmp`, `vect_slp_permute`, `change_vec_perm_layout`, and layout-cost helpers). This chunk consumes those results rather than defining their full invariants.

Cross-file vectorizer dependencies include data-reference analysis, alignment/dependence analysis, target cost hooks, vector type selection, statement transformation, live lane extraction, early-exit vectorization, load-lanes support, vector permutation mask generation, dominance checks, pattern recognition, and region entry insertion. Key calls include `vect_analyze_data_refs`, `vect_analyze_data_ref_accesses`, `vect_pattern_recog`, `vect_analyze_slp`, `vect_slp_analyze_instance_alignment`, `vect_slp_analyze_instance_dependence`, `vect_record_base_alignments`, `vect_transform_stmt`, `vectorizable_live_operation`, `vectorizable_early_exit`, `vect_finish_stmt_generation`, `record_stmt_cost`, `init_cost`, `add_stmt_cost`, and `can_vec_perm_const_p`.

GCC middle-end dependencies include GIMPLE builders and iterators, SSA use-def APIs, PHI and edge APIs, dominance queries, bitmaps, vector builders, poly-int arithmetic, target vector mode hooks, debug counters, dump APIs, and tree type/conversion helpers.

## Risks And Edge Cases

- The chunk starts inside `materialize`, so the rules that create partitions, layouts, and `fully_folded` context must be checked before line 7930.
- `remove_redundant_permutations` intentionally differs for BB and loop SLP. Extending loop support to BB-style subchains is blocked by realignment concerns.
- A visible comment warns about possible wrong-code risks when future non-bijective load permutes force load permutations but scalar defs no longer match lane contents for live-lane vectorization.
- `decide_masked_load_lanes` mutates the mask subtree after SLP discovery rather than rediscovering SLP. Refcount correctness and assumptions about uniform-mask representation are critical.
- `legitimize` handles only one common layout for all partitions. Disconnected graph components cannot yet choose separate single layouts.
- `vect_cse_slp_nodes` CSEs only internal nodes with non-empty scalar statement vectors. Some `VEC_PERM_EXPR` and two-operator nodes remain outside this CSE path.
- `vect_slp_can_convert_to_external` relies on BB index order as a dominance candidate for more than two BBs; the comment states that a better sortable dominance order is not implemented.
- All-constant internal nodes without scalar statements are rejected because scheduling cannot determine an insertion point.
- BB live-lane marking uses conservative dominance from the last scalar statement in the node. It may miss vectorizable live extractions when a more precise insertion point would work.
- `vectorizable_bb_reduc_epilogue` only supports direct internal reduction functions and approximates costs rather than using a dedicated target hook.
- The scalar-cost partitioning assert is disabled because current graph partitioning can still double-cost statements or miss exact ownership.
- Profitability for BB regions is per containing loop and treats unmatched scalar/vector loop parts conservatively. If-converted loop handling can reject otherwise profitable subgraphs when scalar `COND_EXPR` code remains.
- `vect_slp_check_for_roots` has several explicit limitations: two-element reductions are pessimized, fold-left reductions are excluded, mixed reduction ops or extern/constant mixing are largely rejected, and `BIT_INSERT_EXPR` roots require constant-length vectors and complete lane coverage.
- `vect_create_constant_vectors` has complex insertion placement for BB vectorization. Throws, PHIs, default defs, and defs outside the region are handled specially; incorrect region marking via GIMPLE UID could move constructor code illegally.
- General lane permutations are limited by `VEC_PERM_EXPR`'s two-input model. Cases requiring three vectors return unsupported and are expected to be lowered earlier on the SLP level.
- Variable-length vector support is available only for repeating/cyclical permutations that can be represented without enumerating every mask element; fallback paths require constant vector length and sometimes constant VF.
- Identity permutation code still emits copies or bit-field/constructor operations to handle type and lane-offset mismatches; unsupported size relationships assert unreachable.
- `vect_schedule_slp_node` computes insertion positions from dominance over child defs and scalar/external defs. It contains special cases for loop preheaders, masked/length loops, trapping BB operations, control-altering statements, and pre-existing vectors, all of which are sensitive to CFG shape.
- SCC scheduling assumes cycles can be broken at PHIs and iterates until all entries are ready. Unexpected non-PHI-only cycles would risk nontermination or assertion failures, though such graphs should have been rejected earlier.
- Store cleanup removes original scalar store stmt infos and nulls the representative only for the root. Other references to removed stmt info must already be inactive or guarded.

## Unresolved Cross-Chunk References

- The beginning of `vect_optimize_slp_pass::materialize`, plus definitions for `build_graph`, `create_partitions`, `start_choosing_layouts`, `forward_pass`, `backward_pass`, layout cost structures, and `get_result_with_layout`, are before this chunk.
- SLP discovery, tree construction, pattern matching, load-permutation lowering, and the meaning of many `SLP_TREE_TYPE` values are defined before this chunk.
- `vect_transform_stmt` and the individual `vectorizable_*` statement transformers are outside this chunk and determine the concrete GIMPLE emitted for non-permutation SLP nodes.
- Target hooks and helpers for vector modes, costs, permute support, load-lanes support, and early exits are outside this file/range.
- The correctness of BB-region splitting in `vect_slp_function` depends on CFG and loop metadata maintained by earlier compiler passes.
- Cleanup and final disposal of SLP instances after scheduling/freeing continue through code outside this range; this chunk only shows immediate scalar call/store removal and representative invalidation.
