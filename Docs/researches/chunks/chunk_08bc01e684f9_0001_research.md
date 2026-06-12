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
