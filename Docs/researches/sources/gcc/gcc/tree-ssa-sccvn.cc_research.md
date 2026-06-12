# Research: sources/gcc/gcc/tree-ssa-sccvn.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_08bc01e684f9_0001: lines 1-8415
- chunk_fc03c946bcdb_0002: lines 8416-9281

## Synthesized Findings

### chunk_08bc01e684f9_0001 lines 1-8415

# Chunk Research: chunk_08bc01e684f9_0001

Source: `sources/gcc/gcc/tree-ssa-sccvn.cc`, lines 1-8415.

## Scope

This chunk contains the GCC tree SSA SCC/RPO value-numbering core from the file preamble through the beginning of `process_bb`. It covers value-number table definitions, reference/n-ary/PHI hashing and lookup, memory alias walking and reference translation, statement visitors, value-id assignment, trap predicates, and the main dominator/RPO elimination helpers. The range ends inside `process_bb`, immediately after PHI initialization and `visit_stmt` for block PHIs, so the rest of block processing and the top-level `do_rpo_vn` driver are cross-chunk.

## APIs and Entry Points

Public or header-visible functions implemented in this chunk include:

- VN metadata and valueization: `has_VN_INFO`, `VN_INFO`, `SSA_VAL`, `rpo_vn_valueize`, `expressions_equal_p`.
- Value-id APIs: `get_constant_value_id`, `get_or_alloc_constant_value_id`, `get_max_value_id`, `get_max_constant_value_id`, `get_next_value_id`, `get_next_constant_value_id`.
- N-ary VN APIs: `vn_get_stmt_kind`, `alloc_vn_nary_op_noinit`, `vn_nary_length_from_stmt`, `init_vn_nary_op_from_stmt`, `vn_nary_op_compute_hash`, `vn_nary_op_eq`, `vn_nary_op_lookup_stmt`, `vn_nary_op_lookup_pieces`, `vn_nary_op_insert_pieces`, `vn_nary_simplify`, `vn_nary_may_trap`.
- Reference VN APIs: `print_vn_reference_ops`, `debug_vn_reference_ops`, `copy_reference_ops_from_ref`, `ao_ref_init_from_vn_reference`, `vn_reference_compute_hash`, `vn_reference_eq`, `vn_reference_operands_for_lookup`, `vn_reference_lookup_pieces`, `vn_reference_lookup`, `vn_reference_lookup_call`, `vn_reference_insert_pieces`, `fully_constant_vn_reference_p`, `vn_reference_may_trap`.
- PRE/FRE-facing lifecycle hooks visible here: `run_rpo_vn`, `eliminate_with_rpo_vn`, and `free_rpo_vn`.

Major internal helpers include `vn_reference_lookup_1/2/3`, `vn_reference_insert`, `vn_reference_lookup_or_insert_for_pieces`, `vn_nary_build_or_lookup_1`, `vn_nary_op_insert_into`, predicated n-ary insertion helpers, `vn_phi_lookup`, `vn_phi_insert`, `set_ssa_val_to`, `visit_copy`, `visit_nary_op`, `visit_reference_op_call`, `visit_reference_op_load`, `visit_reference_op_store`, `visit_phi`, `try_to_simplify`, `visit_stmt`, and methods of `eliminate_dom_walker` and `rpo_elim`.

## State

- `valid_info` owns the active `nary`, `phis`, and `references` hash tables. Entries are allocated from `vn_tables_obstack`; special persistent insertions use `vn_tables_insert_obstack`.
- `last_inserted_ref`, `last_inserted_phi`, `last_inserted_nary`, and `last_pushed_avail` form undo/unwind chains used by the later RPO iteration machinery.
- `constant_to_value_id`, `next_value_id`, and `next_constant_value_id` assign positive value ids to SSA-like values and negative ids to constants.
- `vn_ssa_aux_hash` maps SSA names to `vn_ssa_aux` records containing `valnum`, `expr` for delayed insertion, availability chains, value ids, and visited/needs-insertion flags.
- `VN_TOP` represents the optimistic top lattice value. `set_ssa_val_to` constrains transitions to avoid non-terminating SCC/RPO iteration.
- `vn_valueize`, `vn_context_bb`, `rpo_avail`, and `vn_bb_to_rpo` are global context hooks used by simplification, alias walking, predicate lookup, and availability checks.
- `shared_lookup_references` is a reusable vector for reference lookup operands; callers that need persistence must copy it.
- Elimination state is stored in `eliminate_dom_walker`: local leader availability vectors, queued removals/fixups, EH/abnormal-cleanup bitmaps, counters, and optional PRE `inserted_exprs`.

## Dependencies

The chunk depends broadly on GCC middle-end infrastructure: GIMPLE statements and iterators, SSA names/operands, tree folding and match-and-simplify, alias oracle `ao_ref` and `walk_non_aliased_vuses`, dominator walking, CFG/loop metadata, EH/abnormal edge cleanup, IPA modref/IPCP aggregate constants, devirtualization helpers, internal functions, target mode/endianness helpers, obstacks, hash tables, splay trees, and dump/statistics/debug counters.

The public data shapes for `vn_nary_op_s`, `vn_phi_s`, `vn_reference_op_s`, `vn_reference_s`, `vn_constant_s`, `vn_avail`, `vn_ssa_aux`, `vn_kind`, and `vn_lookup_kind` are declared in `tree-ssa-sccvn.h`; this chunk supplies most of their behavior.

## Control Flow

Initialization is partly outside this chunk, but visible routines allocate and free VN tables, lazily allocate `VN_INFO`, and initialize default definitions. Default parameter SSA names can also seed predicated `name != 0` / `name == 0` facts for `nonnull` arguments.

Statement classification flows through `vn_get_stmt_kind`, then `visit_stmt` dispatches:

- PHIs go to `visit_phi`.
- volatile statements and unsupported forms force defs to varying.
- SSA copies go through `visit_copy`.
- scalar n-ary assignments go through simplification and `visit_nary_op`.
- reference loads and stores use `visit_reference_op_load` / `visit_reference_op_store`.
- calls use constant folding first, then `visit_reference_op_call` only when purity/constness or PRE tail-merging rules make call VN valid.

N-ary VN canonicalizes commutative and comparison operand order while hashing. Lookup valueizes SSA operands, then searches `valid_info->nary`. Inserts can be plain or predicated; predicated entries attach results to basic blocks dominated by condition edges and are queried with `vn_nary_op_get_predicated_value`.

Reference VN first canonicalizes tree references or calls into `vn_reference_op_s` vectors. Lookup tries direct table hits and constant folding, then optionally walks virtual operands with `walk_non_aliased_vuses`. The callbacks can skip non-aliasing defs, use default-def aggregate constants, synthesize full or partial values from memset/constructors/constants/SSA stores/vector stores, or translate references through aggregate copies and memcpy-like calls.

PHI VN first collapses executable arguments that have the same value, handles undefined and backedge values specially, then tries structural PHI CSE. Two-argument PHIs from different blocks can be compared when they are controlled by equivalent conditional branches.

Elimination uses either a dominator walker (`eliminate_dom_walker`) or RPO availability adapter (`rpo_elim`). It replaces redundant definitions with available leaders, inserts delayed singleton expressions when allowed, removes redundant stores, folds modified statements, updates EH/abnormal CFG cleanup state, devirtualizes some calls after propagation, and tracks leader availability by value.

The visible start of `process_bb` sets `vn_context_bb`, preserves loop-closed SSA, substitutes loop iteration info when eliminating, initializes unvisited PHI results to `VN_TOP`, and visits PHIs with backedge handling. The chunk ends before the rest of block statement processing and edge-executability logic.

## Risks and Edge Cases

- Reference equality intentionally ignores or coalesces some offsets while preserving lexical comparison only when requested. Incorrect offset, alias-set, or type-size handling can make memory VN unsound.
- Memory lookup rewrites through aliases, aggregate copies, and memcpy/memset with many endianness, bitfield, vector-mask, and partial-definition cases. The code contains several explicit bailouts for variable sizes, storage-order barriers, reverse storage order, abnormal PHIs, and unsupported byte layouts.
- `shared_lookup_references` is mutable global scratch state. Any caller retaining it without copying risks later overwrite.
- `vn_reference_lookup_3` temporarily mutates call arguments for valueized alias checks and must restore them exactly.
- `set_ssa_val_to` rejects many lattice transitions to guarantee convergence. Relaxing these checks risks non-termination or incorrect constant propagation across PHIs/backedges.
- Predicated n-ary values are valid only when `can_track_predicate_on_edge` says destination-block dominance models the edge predicate safely. Backedges and multi-predecessor joins are restricted.
- Availability queries deliberately use definition-block context to avoid replacing a statement with a leader unavailable at all uses. This is especially sensitive with non-executable edges and loop-closed SSA.
- Elimination defers removals because releasing SSA names during the walk would confuse VN state. Region elimination may need to keep copies for out-of-region uses.
- Type-punning loads may synthesize `VIEW_CONVERT_EXPR` leaders and mark references as `punned`; this is a narrow workaround for later insertion/hoisting constraints.

## Unresolved Cross-Chunk References

- `process_bb` is only partially visible. The remaining statement walk, edge executability updates, predicate insertion at branch exits, destination PHI substitution, and return path continue after line 8415.
- `unwind_state`, `do_unwind`, full `do_rpo_vn_1`, public `do_rpo_vn`, `vn_get_expr_for`, `scc_vn_restore_ssa_info`, `run_fre`, and the `pass_fre` pass class are outside this chunk.
- Initialization of `VN_TOP`, `valid_info`, obstacks, edge flags, RPO arrays, and table unwind state is mostly in later driver code.
- The undo chains populated here (`last_inserted_*`, `last_pushed_avail`, `unwind_to`) are consumed by the later unwind machinery.
- Several helpers are external GCC infrastructure rather than local definitions, including alias walking, modref summaries, IPA aggregate constants, match-and-simplify hooks, loop/vectorization helpers, EH/abnormal cleanup, devirtualization, and CFG cleanup.


### chunk_fc03c946bcdb_0002 lines 8416-9281

# Chunk Research: chunk_fc03c946bcdb_0002

Source: `sources/gcc/gcc/tree-ssa-sccvn.cc`, lines 8416-9281.

## Scope

This chunk covers the end of `process_bb`, the `unwind_state` record and `do_unwind`, the main RPO value-numbering driver `do_rpo_vn_1`, the public wrapper `do_rpo_vn`, and the FRE pass wrapper (`pass_data_fre`, `pass_fre`, `make_pass_fre`). The range begins inside `process_bb`, immediately after the PHI visitor has already initialized and value-numbered each PHI result. Earlier predicate insertion helpers, valueization helpers, table allocation/freeing, and most elimination machinery are outside this chunk.

## APIs and Entry Points

- `process_bb(rpo_elim &avail, basic_block bb, bool bb_visited, bool iterate_phis, bool iterate, bool eliminate, bool do_region, bitmap exit_bbs, bool skip_phis)` is a local worker whose tail is visible here. It value-numbers statements in one basic block, marks executable successors, performs in-walk elimination when allowed, updates availability, and substitutes available values into destination PHI arguments.
- `struct unwind_state` stores per-RPO-index iteration metadata and snapshots of VN table/availability state.
- `do_unwind(unwind_state *to, rpo_elim &avail)` rewinds VN hash-table insertions, obstack allocations, and availability pushes back to the snapshot held by an iteration point.
- `do_rpo_vn_1(function *fn, edge entry, bitmap exit_bbs, bool iterate, bool eliminate, bool skip_entry_phis, vn_lookup_kind kind)` is the central RPO VN implementation. It supports whole-function and SEME-region operation, optional loop iteration, optional elimination, and configurable memory lookup behavior.
- `do_rpo_vn(...)` is the externally visible region-based entry point in this file. It times `TV_TREE_RPO_VN`, delegates to `do_rpo_vn_1`, calls `free_rpo_vn`, and returns accumulated TODO flags.
- `pass_fre` is the GCC GIMPLE pass class for full redundancy elimination. Its `gate`, `set_pass_param`, `clone`, and `execute` methods are visible.
- `make_pass_fre(gcc::context *ctxt)` constructs the FRE pass object.

## Control Flow

The visible tail of `process_bb` handles three related tasks:

- PHI elimination: if a non-virtual PHI result has a different value number, the pass is eliminating, and this is not iterative mode, it queries `avail.eliminate_avail(bb, res)`. A usable leader can replace the PHI only if it is not the PHI result itself and, when loop-closed SSA PHIs are involved, the leader is a GIMPLE minimum invariant. If `may_propagate_copy(res, leader)` allows the copy, the PHI is queued in `avail.to_remove`; otherwise the code leaves a TODO comment about generating a copy statement.
- Successor executability: empty blocks mark all outgoing edges executable immediately. Non-empty blocks defer this until each statement is visited; for switch, conditional, and computed goto terminators, `find_taken_edge` may identify a single known outgoing edge. If no single edge is known at the last statement, all successors are marked executable.
- Statement VN and elimination: each statement initializes unvisited SSA definitions to `VN_TOP`, calls `visit_stmt`, handles terminator edge discovery, then either calls `avail.eliminate_stmt(bb, &gsi)` for non-iterating elimination or pushes live SSA definitions into availability when elimination is not happening in this walk.

Conditional terminator handling is more involved than switch/goto handling. It valueizes the operands, canonicalizes constants to the RHS, tries `gimple_simplify`, falls back to `vn_nary_op_lookup_pieces`, probes a secondary `val != 0` lookup for SSA results, and finally asks `vn_nary_op_get_predicated_value` whether a predicated value exists for the current block. If the edge still is not known, it extracts true/false edges, filters out region exits and untrackable predicate edges, then calls `insert_predicates_for_cond` so downstream blocks can simplify redundant conditions.

After statement processing, non-iterating elimination substitutes PHI arguments in successor blocks. This happens even for non-executable edges so region-exit PHIs are handled. Default definitions are valueized through `SSA_VAL`; ordinary SSA arguments query availability at the argument definition block rather than the use block, which keeps removal decisions and use rewriting consistent.

`do_rpo_vn_1` drives the full pass:

- It sets `default_vn_walk_kind`, verifies unsupported mode combinations, synthesizes a whole-function region when `entry == NULL`, clears old `EDGE_DFS_BACK` markings on entry-destination predecessors, and builds RPO order with `rev_post_order_and_mark_dfs_back_seme`.
- It detects incomplete entry-block predecessor coverage and forces entry PHIs to be skipped when non-region/non-backedge incoming edges exist.
- It builds `bb_to_rpo`, creates `rpo_elim avail`, records global pointers (`vn_bb_to_rpo`, `rpo_avail`), and optionally verifies SEME region entry constraints under `flag_checking`.
- It initializes VN state: `VN_TOP`, value-id counters, `vn_ssa_aux_hash`, VN obstacks, `valid_info`, VN tables, insertion-chain heads, availability undo state, and `vn_valueize = rpo_vn_valueize`.
- It initializes `rpo_state` and executable flags. Each block records its visit count, maximum RPO extent for non-iterating SCC reachability checks, and whether it must be used as an iteration point because it has incoming DFS backedges. The synthetic entry edge and destination block are made executable.
- In iterative mode, it optionally limits compile time by marking latch backedges in deep middle loops executable and disabling iteration for those headers unless a non-latch backedge forces iteration.
- Iterative traversal walks RPO indices linearly. At iteration points it snapshots obstack/table/availability state, skips non-executable blocks, calls `process_bb`, then inspects executable DFS backedges. If a backedge reaches an unvisited iteration point, or if re-visiting destination PHIs changes values or relevant PHI CSE table state, it calls `do_unwind` and jumps `idx` back to the earliest required destination.
- Non-iterative traversal uses an `auto_bitmap worklist` seeded with RPO index 0. Before processing a block, it marks predecessor edges executable when their state cannot be trusted, making PHI processing conservative. Successors whose executable edges remain inside the region and are unvisited are added to the worklist.
- After traversal it gathers statistics and dump output, runs final elimination cleanup when requested, clears global RPO valueization pointers, frees local vectors, and returns TODO flags.

`pass_fre::execute` prepares pass-level requirements around `do_rpo_vn_1`: it computes dominators, initializes loop optimizer state only for iterative operation, invokes whole-function RPO VN with elimination and `VN_WALKREWRITE`, frees VN state, finalizes loop optimizer state, resets SCEV if initialized, and asks for address-taken updating for the late non-iterating FRE variant.

## State

- CFG flags are reused as VN reachability state: `BB_EXECUTABLE` is an alias for `BB_VISITED` earlier in the file, and edges use `EDGE_EXECUTABLE` plus `EDGE_DFS_BACK`.
- `todo` accumulates GCC TODO flags. Known single-edge terminators set `TODO_cleanup_cfg`; later elimination cleanup may add more flags.
- PHI and statement definitions are initially assigned `VN_TOP` on first block visit. In iterative mode repeated visits preserve prior initialization while new value numbers can change.
- `vn_context_bb` is set while processing a block and temporarily changed to a backedge destination while checking destination PHIs during iteration.
- `rpo_state[i].visited` counts visits, `iterate` marks blocks whose incoming backedges are handled optimistically, and `max_rpo` tracks SCC extent for conservative non-iterating predecessor handling.
- `unwind_state` snapshots `vn_tables_obstack`, last inserted reference/PHI/n-ary nodes, and the top of the availability undo stack.
- `do_unwind` mutates the global insertion chains (`last_inserted_nary`, `last_inserted_phi`, `last_inserted_ref`) and table contents in `valid_info`; it also returns pruned `vn_avail` records to `avail.m_avail_freelist`.
- Global pass state set up here includes `VN_TOP`, `next_value_id`, `next_constant_value_id`, `vn_ssa_aux_hash`, `valid_info`, `vn_valueize`, `rpo_avail`, and `vn_bb_to_rpo`.
- `pass_fre` stores one pass parameter, `may_iterate`, which controls whether this pass instance may use iterative RPO VN and whether the late FRE address-taken cleanup is requested.

## Dependencies

This chunk depends on GCC middle-end CFG, SSA, GIMPLE, loop, dominance, bitmap, obstack, and pass-manager infrastructure. Important local and cross-file APIs include:

- CFG/RPO: `rev_post_order_and_mark_dfs_back_seme`, `BASIC_BLOCK_FOR_FN`, `ENTRY_BLOCK_PTR_FOR_FN`, `single_succ_edge`, `FOR_EACH_EDGE`, `EDGE_*`, `BB_*`, `extract_true_false_edges_from_block`, `find_taken_edge`.
- SSA/GIMPLE traversal: `gimple_stmt_iterator`, `gphi_iterator`, `FOR_EACH_SSA_TREE_OPERAND`, `SSA_NAME_DEF_STMT`, `SSA_NAME_IS_DEFAULT_DEF`, `PHI_ARG_DEF_PTR_FROM_EDGE`, `propagate_value`, `may_propagate_copy`.
- VN internals: `VN_INFO`, `SSA_VAL`, `visit_stmt`, `visit_phi`, `rpo_vn_valueize`, `vn_nary_op_lookup_pieces`, `vn_nary_op_get_predicated_value`, `insert_predicates_for_cond`, `can_track_predicate_on_edge`, `valid_info`, `allocate_vn_table`, `free_rpo_vn`.
- Elimination support: `rpo_elim`, `avail.eliminate_avail`, `avail.eliminate_push_avail`, `avail.eliminate_stmt`, `avail.eliminate_cleanup`, `avail.to_remove`, `eliminate_with_rpo_vn`.
- Simplification and valueization: `gimple_simplify`, `vn_valueize`, `vn_valueize_for_srt`, `simplify_replace_tree`, `tree_swap_operands_p`, `swap_tree_comparison`, `build_zero_cst`.
- Loop and analysis support: `loops_state_satisfies_p`, `LOOP_CLOSED_SSA`, `LOOPS_NEED_FIXUP`, `loop_optimizer_init`, `loop_optimizer_finalize`, `loops_list`, `loop_depth`, `superloop_at_depth`, `dominated_by_p`, `calculate_dominance_info`, `scev_initialized_p`, `scev_reset_htab`.
- Diagnostics/statistics/pass infrastructure: `dump_file`, `dump_flags`, `TDF_DETAILS`, `TDF_STATS`, `statistics_*_event`, `pass_data`, `gimple_opt_pass`, `auto_timevar`, `TV_TREE_RPO_VN`, `TV_TREE_FRE`.

## Risks and Edge Cases

- The chunk begins mid-`process_bb`; PHI setup and loop-closed SSA detection are in the previous chunk. Any merged analysis must account for earlier `skip_phis`, `lc_phi_nodes`, and loop-header substitution setup.
- PHI elimination deliberately preserves loop-closed SSA by only replacing loop-closed PHIs with invariants. Relaxing this would risk breaking callers that invoke region VN while loop-closed SSA form is required.
- The visible comment on PHI replacement notes an unresolved path: if a leader exists but `may_propagate_copy` rejects direct propagation, the code currently does not generate a copy statement.
- Region mode and iterative elimination are asserted incompatible. Callers that request both `entry != NULL`, `iterate == true`, and `eliminate == true` will fail checking builds.
- `bb_to_rpo` is allocated for `last_basic_block_for_fn(fn)` but initialized only for blocks in the RPO region. Uses are guarded by reachable/region assumptions; malformed regions or unverified extra entries could index uninitialized entries.
- `statistics_histogram_event(cfun, "RPO iterations", 10*nblk / nex)` assumes at least one executable block. The entry destination is marked executable, so normal operation satisfies this.
- Executable-edge state is reused in-place on CFG edges. The driver clears it for region blocks' predecessors, but interactions with edges outside the region rely on the SEME constraints and conservative marking logic.
- Predicate insertion is skipped for region exits and edges rejected by `can_track_predicate_on_edge`; optimization quality across such boundaries depends on later chunks/passes.
- `do_unwind` assumes insertion chains and hash slots are still consistent with the snapshot. Predicated n-ary entries may restore `unwind_to`, while PHI and reference entries are simply cleared; reference operands are explicitly released.
- Deep-loop compile-time heuristics intentionally stop iterating some loop headers by marking latch backedges executable. This trades precision for compile-time and depends on dominance to distinguish latch-like from irreducible non-latch backedges.
- In non-iterating mode, predecessor edges with untrusted state are marked executable but PHI arguments are not explicitly forced varying at that point; the source comment flags this as an open question.
- `process_bb` marks all successors executable for unknown terminators or unsimplified final statements. This is conservative for correctness but may reduce SCCVN precision.

## Unresolved Cross-Chunk References

- The first visible line is inside `process_bb`; its signature, `vn_context_bb` setup, loop-closed SSA detection, loop-header substitution, and initial PHI visitation begin before line 8416.
- `rpo_elim` and the implementation of its availability/elimination methods are outside this chunk.
- `visit_stmt`, `visit_phi`, `VN_INFO`, `SSA_VAL`, `rpo_vn_valueize`, and the VN lattice semantics around `VN_TOP` are defined earlier.
- Predicate support (`insert_predicates_for_cond`, `can_track_predicate_on_edge`, `vn_nary_op_get_predicated_value`) is defined earlier and only called here.
- `rev_post_order_and_mark_dfs_back_seme` is external to this visible range; it determines the RPO order, DFS backedge flags, and non-iterating SCC extents that this driver trusts.
- `free_rpo_vn` and `eliminate_with_rpo_vn` are referenced here but implemented earlier.
- Pass registration beyond `make_pass_fre` is outside this chunk; this range only exposes the pass factory and class behavior.
- The file continues after `#undef BB_EXECUTABLE`; any following pass definitions or helpers are outside the requested line range.

