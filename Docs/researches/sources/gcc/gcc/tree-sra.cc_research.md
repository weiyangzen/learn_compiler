# Research: sources/gcc/gcc/tree-sra.cc

## Purpose
`tree-sra.cc` implements GCC's Scalar Replacement of Aggregates (SRA) pass. The file documents and realizes both early and late intraprocedural SRA modes, plus logic shared with early IPA-related regularization decisions. Its job is to identify aggregate variables and aggregate subregions that can be represented as scalar temporaries, then rewrite GIMPLE so later scalar optimizers can operate on fields/elements directly.

## Important APIs and data structures
- `enum sra_mode` selects early IPA regularization, early intra-procedural SRA, or late intra-procedural SRA.
- `struct access` is the core analysis object. It records a base declaration, bit offset/size, original expression, type, owning statement, tree relationships (`parent`, `first_child`, `next_sibling`, `next_grp`), assignment-propagation links, replacement decl, and many flags such as `grp_to_be_replaced`, `grp_covered`, `grp_unscalarizable_region`, `grp_total_scalarization`, and `grp_same_access_path`.
- `struct assign_link` connects LHS/RHS aggregate accesses across assignments so subaccesses and write state can propagate between equivalent aggregate regions.
- Global analysis state includes `candidate_bitmap`, `candidates`, `should_scalarize_away_bitmap`, `cannot_scalarize_away_bitmap`, `disqualified_constants`, `passed_by_ref_in_call`, `base_access_vec`, and the RHS/LHS work queues.
- Candidate/type gating APIs:
  - `type_internals_preclude_sra_p`
  - `maybe_add_sra_candidate`
  - `find_var_candidates`
- Access collection and shaping APIs:
  - `create_access`
  - `scan_function`
  - `sort_and_splice_var_accesses`
  - `build_access_trees`
  - `propagate_all_subaccesses`
- Scalarization decision APIs:
  - `totally_scalarizable_type_p`
  - `totally_scalarize_subtree`
  - `analyze_access_subtree`
  - `analyze_all_variable_accesses`
  - `sra_get_max_scalarization_size`
- Rewrite APIs:
  - `create_access_replacement`
  - `generate_subtree_copies`
  - `sra_modify_expr`
  - `sra_modify_assign`
  - `sra_modify_call_arg`
  - `sra_modify_function_body`
  - `initialize_parameter_reductions`
- Pass entry points:
  - `perform_intra_sra`
  - `make_pass_sra_early`
  - `make_pass_sra`
- Cross-file helper exposed for other code:
  - `sra_total_scalarization_would_copy_same_data_p`

## Control flow
The pass runs in four broad phases, matching the file header comments and the implementation in `perform_intra_sra`.

1. Candidate discovery:
- `sra_initialize` allocates bitmaps, hash tables, obstack state, and access/link pools.
- `find_var_candidates` walks parameters and local variables.
- `maybe_add_sra_candidate` rejects non-aggregates, escaping/globally memory-resident objects, volatile or incomplete types, zero/flexible/non-fixed-size types, `va_list` in early mode, and aggregates whose internal fields/elements make scalarization unsafe.

2. Function scan and access recording:
- `scan_function` walks every basic block and relevant GIMPLE statement.
- `scan_visit_addr` disqualifies candidates whose addresses are taken in unsupported contexts.
- `build_accesses_from_assign`, `build_access_from_call_arg`, and `build_access_from_expr_1` turn aggregate reads/writes into `access` objects via `create_access`.
- Aggregate assignment pairs also create `assign_link` objects so later analysis can propagate child accesses between source and destination aggregates.

3. Access analysis and scalarization decisions:
- `sort_and_splice_var_accesses` sorts accesses by offset/size, merges identical regions into representative groups, and rejects partially overlapping layouts.
- `build_access_trees` nests representative accesses into containment trees.
- `propagate_all_subaccesses` uses assignment links and work queues to infer additional child accesses and write coverage across copies.
- For candidates marked as removable whole aggregates, `totally_scalarizable_type_p`, `can_totally_scalarize_forest_p`, and `totally_scalarize_subtree` try to synthesize full child coverage of the aggregate layout, bounded by `sra_get_max_scalarization_size`.
- `analyze_access_subtree` is the core decision procedure: it propagates read/write properties through the tree, marks uncovered regions, chooses when scalar replacements are worthwhile, may normalize integral replacement types to exact-width integer types, and can create debug-only replacements for write-only regions.
- `analyze_all_variable_accesses` orchestrates all of the above and disqualifies variables that end with no real replacements.

4. GIMPLE rewrite:
- `sra_modify_function_body` walks the function again and rewrites returns, assignments, calls, deferred-init intrinsics, and asm operands.
- `sra_modify_expr` replaces single aggregate references with scalar temporaries and emits copy-in/copy-out statements when child replacements exist.
- `sra_modify_assign` handles the hardest cases: aggregate-to-aggregate assignments, constructor/clobber forms, mixed scalarized/unscalarized coverage, and fallback refreshes when type conversion or union layout prevents direct scalar-to-scalar transfer.
- `generate_subtree_copies`, `init_subtree_with_zero`, `clobber_subtree`, and deferred-init helpers materialize the new GIMPLE statements.
- `initialize_constant_pool_replacements` and `initialize_parameter_reductions` seed replacement values at function entry.
- Early and late pass classes expose the implementation through `make_pass_sra_early` and `make_pass_sra`.

## Dependencies
- Uses GCC middle-end IR heavily: `tree`, `gimple`, SSA utilities, CFG iterators, walkers, folding, alias utilities, and statement update helpers.
- Includes `tree-sra.h` for shared declarations and `tree-ssa-alias-compare.h` for TBAA-sensitive type equality checks in assignment scanning.
- Depends on alias/type logic such as `reference_alias_ptr_type`, `types_equal_for_same_type_for_tbaa_p`, and `get_ref_base_and_extent`.
- Uses target and optimization configuration through params like `param_sra_max_propagations`, `MOVE_MAX`, `get_move_ratio`, and `flag_tree_sra`.

## Integration points
- Registered as two GIMPLE passes: `"esra"` and `"sra"`, both requiring CFG and SSA; the late pass additionally requests `TODO_update_address_taken` at start.
- Produces new temporary declarations and SSA uses/defs that downstream optimizers and DSE can simplify.
- Preserves or synthesizes debug info through `DECL_DEBUG_EXPR` setup and debug bind generation.
- Handles special GCC internal calls such as `IFN_DEFERRED_INIT`.
- The exported `sra_total_scalarization_would_copy_same_data_p` lets other code compare whether two types would preserve identical copied bits under total scalarization.

## Risks
- The logic is highly layout-sensitive: bit offsets, padding, reverse storage order, partial bit-field coverage, and TBAA/type-conversion mismatches all influence correctness.
- The file contains many bailouts that disqualify a whole candidate when offsets, sizes, or overlap properties are not fixed or not byte-aligned enough; missed bailouts would be correctness bugs, while overly conservative bailouts reduce optimization.
- Assignment propagation is budget-limited (`param_sra_max_propagations`), so behavior can depend on propagation caps rather than only semantic structure.
- Rewriting aggregate assignments around unions, abnormal edges, and statements that must end basic blocks is explicitly fragile and handled with conservative fallbacks.
- Debug-only replacements and warning propagation add another dimension of state that can diverge from optimization replacements if modified carelessly.

## Test/build signals
- The file embeds many references to regression history and corner cases: PR 42154, PR 41089, PR 42196, PR 42398, PR70602, and specific torture tests in comments.
- `verify_sra_access_forest` and `verify_all_sra_access_forests` provide internal consistency checks under checking builds.
- The pass emits `statistics_counter_event` counters for created replacements, modified expressions, subtree copy statements, deleted statements, and scalarized aggregates; these are useful runtime signals when evaluating pass behavior.
- Pass TODO flags indicate required follow-up compiler maintenance: SSA update always, and CFG cleanup when rewrites affect edges/exception handling.
