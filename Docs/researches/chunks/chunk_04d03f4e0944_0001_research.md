# Chunk Research: chunk_04d03f4e0944_0001

Source path: `sources/gcc/gcc/tree-vect-slp.cc`
Line range: 1-7929

## Scope Summary

This chunk contains the front half of GCC's SLP vectorization implementation for both loop and basic-block vectorization. It covers SLP node allocation and lifetime, recursive SLP graph discovery, operand compatibility checking, grouped-store and reduction instance creation, load-permutation lowering, SLP pattern application, and most of the vector-layout optimization pass through the beginning of `vect_optimize_slp_pass::materialize`.

The chunk does not include final SLP operation analysis, cost/profitability for BB vectorization, later layout cleanup and legalization, or the final scheduling/vector code generation routines. Those start after this chunk and are cross-chunk dependencies.

## APIs And Entry Points In This Chunk

Public or externally visible routines defined here include:

- `vect_slp_init` / `vect_slp_fini`: initialize and tear down the global `_slp_tree` object allocator and delete any still-linked SLP nodes.
- `_slp_tree::operator new/delete`, constructor, destructor, and `_slp_tree::push_vec_def`: manage SLP node storage, global intrusive list membership, vector-def extraction from generated GIMPLE statements or PHIs, and default field initialization.
- `vect_free_slp_tree` and `vect_free_slp_instance`: reference-counted destruction for SLP graphs and instance-level vectors.
- `_slp_instance::location`: chooses a useful dump/user location from root statements or the SLP root node.
- `vect_create_new_slp_node` overloads: construct internal, external, and permutation SLP nodes from scalar statements, scalar operands, or a desired operand count.
- `vect_get_place_in_interleaving_chain`: maps a data-reference statement to its lane offset inside a grouped access chain.
- `can_duplicate_and_interleave_p`: checks whether variable-length vector scalar operands can be duplicated/interleaved by building larger integer element vectors and using target-supported constant permutes.
- `compatible_calls_p`: validates whether two `gcall`s are close enough to sit in the same SLP node, including combined function identity, FMA/FMS allowance, call target/type compatibility, and equality of non-vectorized operands.
- `vect_load_perm_consecutive_p`: checks whether a load permutation is a consecutive lane slice.
- `vect_analyze_slp`: the main chunk-level SLP discovery entry point. It builds SLP instances for grouped stores, loop stores, alternate defs, BB roots, reductions, only-live loop values, and vectorizable loop conditions, then applies SLP pattern matching and load-permutation lowering.

Important static routines that form the discovery pipeline include:

- `vect_get_operand_map`, `vect_slp_child_index_for_operand`, and `slp_oprnds::get_op_for_slp_child`: define and consume the nontrivial mapping between GIMPLE operands and SLP child indices for comparisons, `VIEW_CONVERT_EXPR`, gathers/scatters, masked load/store calls, mask calls, `CLZ`/`CTZ`, and SIMD lane calls.
- `vect_get_and_check_slp_defs`: extracts each scalar lane's operand definitions, validates def types, handles reduction operands, recognizes gather/scatter offsets, tries legal operand swapping, and fills `_slp_oprnd_info` vectors for recursive build.
- `vect_build_slp_tree_1`: validates that a vector of scalar statements is isomorphic enough for one SLP node, including statement vectorizability, operation code matching, call compatibility, PHI/trapping basic-block consistency, shifts with scalar operands, `COND_EXPR` comparison swapping/inversion, load/store grouping, gather/scatter consistency, and target vector type constraints.
- `vect_build_slp_tree` and `vect_build_slp_tree_2`: cache, recursively discover, split, and construct actual SLP graph nodes. These are the core graph builders.
- `vect_analyze_slp_instance`, `vect_build_slp_instance`, `vect_analyze_slp_reduc_chain`, `vect_analyze_slp_reduction`, `vect_analyze_slp_reduction_group`, and `vect_analyze_slp_reductions`: construct concrete SLP instances for stores, constructors/control-flow roots, reduction groups, and reduction chains.
- `vect_lower_load_permutations`: converts hard load permutations into explicit SLP permutation trees or load-lanes-friendly structures.

The chunk also defines debug/dump utilities:

- `vect_print_slp_tree`, `vect_print_slp_graph`, `debug(slp_tree)`, `debug(slp_instance)`, and `dot_slp_tree` variants.

The layout optimizer introduced in this chunk includes:

- `slpg_layout_cost`, `slpg_vertex`, `slpg_partition_info`, and `slpg_partition_layout_costs`.
- `vect_optimize_slp_pass` methods from graph construction through `forward_pass`, `backward_pass`, `get_result_with_layout`, and the opening of `materialize`.

## Control Flow

SLP discovery is driven by `vect_analyze_slp`. It creates a `scalar_stmts_to_slp_tree_map_t` cache, then discovers candidate SLP roots from different vectorization contexts:

1. Grouped stores from `vinfo->grouped_stores` are analyzed first through `vect_analyze_slp_instance`.
2. For loops, non-grouped stores and alternate definitions are also wrapped as single-statement SLP store instances via `vect_build_slp_instance`.
3. For BB vectorization, roots collected in `bb_vec_info::roots` are transformed to pattern statements where needed and passed to `vect_build_slp_instance`.
4. For loops, reductions are gathered and analyzed through `vect_analyze_slp_reductions`, including grouped reductions, single-lane reductions, and reduction chains.
5. Loop exit live values, usually inductions, are converted into one-lane reduction-group-style SLP instances when they are only live.
6. Vectorizable loop conditions (`gcond`) are lowered into SLP instances rooted at the boolean argument feeding the condition.

Recursive graph construction flows through `vect_build_slp_tree`, which first checks the `bst_map` cache. Successful cached nodes have their reference count incremented and their `max_nunits` folded into the caller's requirement. Failed cached nodes return their saved `matches` bitmap. New builds allocate a stub `_slp_tree`, insert it into the cache to support cycles/backedges, enforce the discovery size limit, then delegate to `vect_build_slp_tree_2`.

`vect_build_slp_tree_2` first derives operand count from GIMPLE argument count or the special operand map. For loop PHIs, it can terminate or skip specific PHI operands: induction initial/latch inputs, reduction initial values, reduction backedges, nested cycles, and first-order recurrences are all handled specially. It then calls `vect_build_slp_tree_1` to check statement isomorphism and vector type validity before building child nodes.

Important special cases in `vect_build_slp_tree_2`:

- Grouped loads normally terminate recursion by becoming load SLP nodes with an optional `SLP_TREE_LOAD_PERMUTATION`.
- Masked permuted loads are rebuilt as an unpermuted whole-group load plus an SLP `VEC_PERM_EXPR`, with restrictions for gaps, striding, and vector-only grouped access.
- `BIT_FIELD_REF` extraction from a vector SSA name becomes a permutation node over a synthetic external vector-def node.
- Loop-only associative chains can be linearized, sorted by def type and operation, recursively matched lane-by-lane, and rebuilt as a balanced SLP chain. This avoids relying only on two-operand swapping.
- Two-operator nodes, such as mixed plus/minus or FMA/FMS, are represented by computing both operation variants and using a `VEC_PERM_EXPR` lane permutation to choose lanes.
- BB vectorization may fall back to external scalar vector construction when internal operand SLP discovery fails and the operand is safe to externalize.

Store instance discovery in `vect_analyze_slp_instance` can split store groups after failure. In BB vectorization it splits at vector-size boundaries using `vect_split_slp_store_group`. In loop vectorization it can split RHS discovery into arbitrary pieces, then either interleave the RHS nodes through `vect_build_slp_store_interleaving` or use store-lanes when target support and heuristics prefer it.

Reduction analysis has two paths. `vect_analyze_slp_reductions` first tries to combine multiple reduction statements into a grouped reduction, and if that fails, subsets or single reductions are analyzed. `vect_analyze_slp_reduc_chain` follows reduction SSA chains by `STMT_VINFO_REDUC_IDX`, can linearize associative chains manually, creates cyclic PHI/reduction nodes, and records `vect_reduc_info` in `loop_vec_info::reduc_infos`.

After discovery, `vect_analyze_slp` applies SLP pattern matching through `vect_match_slp_patterns`. If patterns rewrite any graph, `optimize_load_redistribution` looks for permute nodes that can be converted back into direct load nodes and CSEd through the build map. Loop instances can then be rediscovered with single lanes when load/store-lanes is preferred and legal. Finally, `vect_lower_load_permutations` rewrites grouped load permutations that are unlikely or impossible to implement directly into explicit interleaving/permutation trees.

The layout optimizer control flow in this chunk is mostly self-contained up to materialization:

1. `build_graph` walks all SLP instances, assigns each `slp_tree` a graph vertex, records leaves, and builds use-to-def edges.
2. `create_partitions` computes SCCs and partitions them either as whole SCCs for size optimization or by containing CFG loop for speed optimization.
3. `start_choosing_layouts` collects candidate bijective layouts from existing load and lane permutations, marks fixed-layout partitions, computes node/edge weights, and initializes per-partition layout cost storage.
4. `forward_pass` walks partitions from leaves to roots, choosing provisional layouts based on incoming and internal costs.
5. `backward_pass` walks partitions in reverse, combines forward and backward costs, and finalizes each partition's layout.
6. `get_result_with_layout` creates or reuses nodes that provide a node's result in a requested layout, either by reordering external/constant scalar operands, duplicating and adapting existing permute nodes, or inserting a new `VEC_PERM_EXPR`.
7. `materialize` starts at line 7919 but its body is cut off by this chunk at line 7929.

## State And Data Structures

Global state in this chunk is intentionally small but important:

- `slp_tree_pool` is an `object_allocator<_slp_tree>` used by `_slp_tree::operator new/delete`.
- `slp_first_node` is the head of an intrusive list of allocated SLP nodes. `vect_slp_fini` deletes all nodes reachable from this list.

`_slp_tree` state initialized here includes scalar statements, scalar operands, child SLP nodes, live lanes, vector definitions, load/lane permutations, vector type, def type, operation code, gather/scatter base and scale, lane count, max vector units, reduction cycle info, reference count, failed-match cache, and arbitrary pattern data. The destructor releases all owned vectors and deletes optional data.

SLP instance state created here includes:

- `SLP_INSTANCE_TREE`: root SLP graph.
- `SLP_INSTANCE_LOADS`: later-populated load nodes.
- `SLP_INSTANCE_ROOT_STMTS`: root scalar statements for stores, constructors, or control flow.
- `SLP_INSTANCE_REMAIN_DEFS`: remaining scalar defs needed for instance roots.
- `SLP_INSTANCE_KIND`: store, constructor, gcond, reduction group, or reduction chain.
- `reduc_phis`, `cost_vec`, and `subgraph_entries`, initialized for later passes.

The recursive build cache is `scalar_stmts_to_slp_tree_map_t`, keyed by `vec<stmt_vec_info>` with hash/equality based on GIMPLE UIDs and pointer equality. It stores both successful nodes and failed stub nodes, with failed nodes carrying a `bool` match vector.

Operand collection uses `_slp_oprnd_info` with per-operand `def_stmts`, scalar `ops`, first operand type, first def type, pattern flag, and first gather/scatter description. `vect_get_and_check_slp_defs` mutates this state as it sees each lane.

Reduction state is carried through both statement info and node state. `REDUC_GROUP_FIRST_ELEMENT` aliases `first_element` for non-data-ref reduction groups. `SLP_TREE_REDUC_IDX` and `cycle_info.id` connect nodes to `loop_vec_info::reduc_infos`, whose entries are allocated in this chunk for reduction PHIs and reduction chains.

Load/store group state relies heavily on `DR_GROUP_FIRST_ELEMENT`, `DR_GROUP_NEXT_ELEMENT`, `DR_GROUP_GAP`, `DR_GROUP_SIZE`, grouped-access flags, strided flags, vector-only flags, data-reference direction, and target load/store-lanes support. `vect_split_slp_store_group` mutates these DR group links and gaps.

Layout optimization state includes:

- `m_slpg`: graph with use-to-def edges.
- `m_vertices`: maps graph vertices back to `slp_tree`, partition IDs, degrees, and execution-frequency weights.
- `m_leafs`: graph start points for reverse walks.
- `m_perms`: candidate layout permutations, with layout 0 meaning no change.
- `m_partitions` and `m_partitioned_nodes`: SCC/loop partitioning and topological ordering.
- `m_partition_layout_costs`: per partition/layout forward, internal, and backward costs.
- `m_node_layouts`: memoized rematerialized nodes for specific layouts, allocated at the start of `materialize`.

## Dependencies

This chunk depends on broad GCC vectorizer and middle-end infrastructure:

- GIMPLE classes and helpers: `gassign`, `gcall`, `gphi`, `gimple_arg`, `gimple_get_lhs`, `gimple_assign_rhs_code`, `gimple_call_combined_fn`, `gimple_phi_arg_edge`, use-def iteration, and immediate use APIs.
- Tree/type utilities: `tree`, `tree_code`, `code_helper`, `types_compatible_p`, `operand_equal_p`, `build_zero_cst`, `signed_or_unsigned_type_for`, `TYPE_VECTOR_SUBPARTS`, `VECTOR_TYPE_P`, `TREE_CODE_CLASS`, and bit-field helpers.
- Vectorizer state and macros from `tree-vectorizer.h`: `vec_info`, `loop_vec_info`, `bb_vec_info`, `stmt_vec_info`, `STMT_VINFO_*`, `LOOP_VINFO_*`, `BB_VINFO_*`, `DR_GROUP_*`, `SLP_TREE_*`, and `SLP_INSTANCE_*`.
- Target/vector APIs: `get_vectype_for_scalar_type`, `vect_get_vector_types_for_stmt`, `directly_supported_p`, `can_vec_perm_const_p`, `vect_gen_perm_mask_checked`, `vect_load_lanes_supported`, `vect_store_lanes_supported`, `vectorizable_internal_fn_p`, `vectorizable_slp_permutation_1`, and `vect_transform_slp_perm_load_1`.
- Loop/CFG and profiling APIs: dominance queries, loop headers/latches, exit edges, `graphds_dfs`, `graphds_scc`, `new_graph`, `add_edge`, `basic_block::count`, and `optimize_bb_for_speed_p`.
- Pattern subsystem symbols referenced here: `slp_patterns`, `num__slp_patterns`, `vect_pattern`, `slp_tree_to_load_perm_map_t`, and `slp_compat_nodes_map_t`.
- Dump/debug infrastructure: `dump_enabled_p`, `dump_printf_loc`, `DUMP_VECT_SCOPE`, `dump_metadata_t`, `dump_user_location_t`, and `debug_dump_context`.

Several functions are forward-declared in this chunk but implemented later in the file: `vect_transform_slp_perm_load_1`, `vectorizable_slp_permutation_1`, and `vect_slp_can_convert_to_external`. Their behavior is assumed by discovery and layout-cost code before their definitions appear in a later chunk.

## Risks And Fragile Areas

The SLP build cache stores `vec<stmt_vec_info>` keys and keeps an extra reference on successful `slp_tree` nodes. Correct reference-counting is critical: success paths increment for cache reuse, child sharing, store interleaving, and rediscovery; failure paths must release vectors and partially built children. Bugs here can produce leaks, dangling child pointers, or double frees.

`vect_get_and_check_slp_defs` combines several fragile behaviors: operand map decoding, gather/scatter offset handling, PHI backedge checks, pattern-statement substitution, reduction-def forcing, commutative swapping, and BB fallback to external defs. Small mismatches can silently change a recursive build into an external scalar vector construction, leaving correctness to later legality and cost checks.

Reduction handling is especially subtle. Reduction chain detection relies on `STMT_VINFO_REDUC_IDX`, `STMT_VINFO_REDUC_DEF`, `REDUC_GROUP_FIRST_ELEMENT`, and manually wired PHI backedges. Several comments note incomplete modeling, especially conversions around reduction paths, fold-left reductions, double-reduction metadata, and reduction chain PHI identification.

The associative-chain path in `vect_build_slp_tree_2` does brute-force lane operand swapping and has explicit soft/hard failure behavior to avoid quadratic retrying. It only runs for loop vectorization, only for suitable wrapping integer or associative floating-point math, and deliberately excludes reductions. It has known ICE-risk comments around inserting a zero constant when the first operand is partially negated and all front operands are constant/external.

Grouped load and store lowering is target-sensitive. The code makes early decisions before a final vector factor is fixed, especially in `vect_lower_load_permutations`. Comments call out incomplete support for non-power-of-two lane counts, masked grouped loads, store-lane synchronization with later `get_load_store_type`, and possible suboptimal fallback lane filling.

Masked loads are constrained in multiple places. Permuted masked loads are rewritten only for safe grouped cases, and single-lane rediscovery is avoided for some masked grouped loads to avoid ICEs. This makes masked access support dependent on both discovery shape and later transform routines.

Variable-length vector support is guarded by `can_duplicate_and_interleave_p` and by uniform-value checks. Nonuniform external/constant scalar operand vectors can be rejected when the vector mode size is not constant. This path relies on target support for specific intermediate integer vector permutes.

The layout optimizer only considers bijective permutations and uses cost heuristics rather than exact target costs in some places. It assigns fallback costs when an existing layout looks unsupported but might be fixable, which helps avoid special cases but can hide invalid pre-existing graph shapes until later legalization. It also freezes layouts for stores, grouped loads without explicit permutations, complex lane-dependent operations, constructors, and fold-left reduction chains.

The chunk ends inside `vect_optimize_slp_pass::materialize`, so the actual mutation of selected layouts is incomplete in this view. Any conclusions about final graph rewrites, redundant permutation cleanup, masked load-lanes decisions, and pass legality require later chunks.

## Unresolved Cross-Chunk References

This chunk calls or depends on routines implemented after line 7929:

- The remainder of `vect_optimize_slp_pass::materialize`, plus `remove_redundant_permutations`, `dump`, `decide_masked_load_lanes`, `legitimize`, `run`, `vect_cse_slp_nodes`, and the public `vect_optimize_slp` wrapper.
- SLP operation analysis and conversion routines such as `vect_update_slp_vf_for_node`, `vect_make_slp_decision`, `vect_slp_analyze_node_operations`, `vect_slp_analyze_operations`, and BB profitability/scalar-cost routines.
- `vect_slp_can_convert_to_external`, which is used in this chunk as a BB fallback gate but defined later.
- The concrete implementations of permutation and load transformation helpers forward-declared at the top: `vect_transform_slp_perm_load_1`, `vect_transform_slp_perm_load`, `vectorizable_slp_permutation_1`, and `vectorizable_slp_permutation`.
- Final SLP scheduling and code generation routines such as `vect_create_constant_vectors`, `vect_get_slp_defs`, `vect_schedule_slp_node`, `vectorize_slp_instance_root_stmt`, `vect_schedule_scc`, and `vect_schedule_slp`.
- BB SLP region/function entry points beginning after this chunk, including root detection, partitioning, profitability, and `vect_slp_function`.

The file-level report should merge this chunk with later chunks before describing whole-file behavior, because this chunk only reaches graph discovery and partial layout optimization, not final legality, costing, scheduling, or transformation.
