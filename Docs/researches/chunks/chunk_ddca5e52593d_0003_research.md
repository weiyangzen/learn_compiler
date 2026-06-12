# Chunk Research: chunk_ddca5e52593d_0003

Source: `sources/gcc/gcc/gimplify.cc`, lines 16674-22107.

## Scope

This chunk begins inside `gimplify_omp_task` after the function header at line 16668 and continues through most of the late gimplification driver, ending in `gimplify_hasher::equal`. It covers OpenMP/OpenACC loop, workshare, target, atomic, dispatch, metadirective, and ordered lowering; the central `gimplify_expr` dispatcher; function body gimplification; type-size gimplification; instrumentation wrapping; `va_arg` handling; assignment helper construction; and temporary-expression hash support.

## APIs and Entry Points

- `gimplify_omp_task(tree *expr_p, gimple_seq *pre_p)` continuation: validates taskwait clauses, scans and adjusts task clauses, gimplifies task bodies in a pushed context, builds `GIMPLE_OMP_TASK`, and clears `*expr_p`.
- `gimplify_omp_taskloop_expr(tree type, tree *tp, gimple_seq *pre_p, tree orig_for_stmt)`: forces taskloop bounds/steps into constants or temporaries before the taskloop context and adds `firstprivate` clauses for temporaries.
- `find_standalone_omp_ordered(tree *tp, int *walk_subtrees, void *)`: tree-walk helper locating standalone `OMP_ORDERED` nodes while stopping at nested SIMD/parallel/target regions.
- `gimplify_omp_loop_xform(tree *expr_p, gimple_seq *pre_p)`: lowers already-transformed `OMP_TILE`/`OMP_UNROLL` constructs into ordinary gimplified loops with labels, gotos, and optional unroll annotations.
- `gimplify_omp_for(tree *expr_p, gimple_seq *pre_p)`: main lowering for `OMP_FOR`, `OMP_SIMD`, `OMP_DISTRIBUTE`, `OMP_TASKLOOP`, `OMP_TILE`, `OMP_UNROLL`, and `OACC_LOOP`.
- `note_no_context_vars(tree *tp, int *, void *data)`: temporary context-assignment helper for copied reduction trees.
- `gimplify_omp_loop(tree *expr_p, gimple_seq *pre_p)`: rewrites generic OpenMP `loop` constructs into `OMP_SIMD` plus optional wrapping `OMP_FOR`/`OMP_DISTRIBUTE`/`OMP_PARALLEL`, according to `bind`.
- `find_omp_teams`, `computable_teams_clause`, `optimize_target_teams`: inspect and precompute `teams` metadata for target regions.
- `gimplify_omp_workshare(tree *expr_p, gimple_seq *pre_p)`: common lowering for OpenMP/OpenACC workshare/target/data/teams/scope constructs into `GIMPLE_OMP_*`.
- `gimplify_omp_target_update(tree *expr_p, gimple_seq *pre_p)`: lowers standalone target update/enter/exit data constructs and rewrites OpenACC `if_present`/`finalize` map kinds.
- `goa_lhs_expr_p`, `goa_stabilize_expr`, `gimplify_omp_atomic`: stabilize and lower OpenMP atomic read/write/update/capture forms into `GIMPLE_OMP_ATOMIC_LOAD` and `GIMPLE_OMP_ATOMIC_STORE`.
- `gimplify_transaction(tree *expr_p, gimple_seq *pre_p)`: wraps transaction body in a bind, gimplifies it, and emits `GIMPLE_TRANSACTION`.
- `gimplify_omp_ordered(tree expr, gimple_seq body)`: validates doacross/source/sink ordered clauses and builds `GIMPLE_OMP_ORDERED` or a nop on failure.
- `gimplify_omp_interop`, `gimplify_omp_dispatch`, `gimplify_omp_metadirective`, `gimplify_omp_declare_mapper`: lower newer OpenMP constructs for interop, dispatch, metadirectives, and mapper declarations.
- `expand_omp_metadirective` and `expand_late_variant_directive`: build dynamic dispatch code for metadirective candidates, either immediately gimplified or deferred with `OMP_NEXT_VARIANT`.
- `gimplify_expr(tree *expr_p, gimple_seq *pre_p, gimple_seq *post_p, bool (*gimple_test_f)(tree), fallback_t fallback)`: the central recursive GENERIC-to-GIMPLE dispatcher.
- Overload `gimplify_expr(..., bool allow_ssa)`: wraps the main dispatcher and forces final SSA results into initialized temporaries when requested.
- `gimplify_type_sizes`, `gimplify_one_sizepos`: gimplify variable-sized type bounds, field offsets, and size expressions.
- `gimplify_body(tree fndecl, bool do_parms)`: creates the gimplification context for a function, handles parameters, body lowering, outer bind normalization, verification, and OpenMP implicit-target context cleanup.
- `flag_instrument_functions_exclude_p`, `build_instrumentation_call`, `gimplify_function_tree`: top-level function gimplification and optional profiling/TSan function entry/exit wrapping.
- `dummy_object`, `gimplify_va_arg_expr`: lower `VA_ARG_EXPR` to `IFN_VA_ARG`, with diagnostics/trap emission for invalid promoted types.
- `gimplify_assign`: helper to append a gimplified assignment.
- `gimplify_hasher::hash` and `gimplify_hasher::equal`: hash/equality support for temporary expression caching.

## Control Flow

The first major path lowers loop-like OpenMP constructs. `gimplify_omp_for` normalizes combined constructs by finding inner loops, moving pre-body code, applying loop transforms, validating non-rectangular restrictions, and choosing an OpenMP region type. It scans clauses before loop-bound gimplification, may pre-gimplify taskloop bound expressions outside the task context, tracks doacross ordered loops, creates or notices iterator privacy/linear/lastprivate clauses, rewrites non-register loop indices through temporaries, gimplifies bounds and increments, then builds a `gomp_for`. `OMP_TASKLOOP` is special: it is split into an outer taskloop, an explicit task, and an inner taskloop, with clauses distributed or duplicated according to runtime semantics.

`gimplify_omp_loop` handles generic `loop` by defaulting `order(concurrent)`, deriving or checking `bind`, rejecting unsupported clause combinations, rewriting the node to `OMP_SIMD`, and optionally nesting it under generated `OMP_FOR`, `OMP_DISTRIBUTE`, and `OMP_PARALLEL` constructs. It copies and repairs clauses for each wrapper, including cloned reduction initializers/mergers when placeholders need distinct decls.

Target/workshare lowering flows through `gimplify_omp_workshare`. It classifies the region, builds iterator loops for target clauses, scans clauses, optionally calls `optimize_target_teams`, gimplifies the body with an extra context for target/data/host-teams regions, inserts target-data cleanup calls in `try/finally`, adjusts clauses, then emits the matching GIMPLE OMP target/sections/single/scope/teams tuple. Standalone update/enter/exit constructs take a shorter path through `gimplify_omp_target_update`.

Atomic lowering first creates a load temporary, uses `goa_stabilize_expr` to replace uses of the atomic lhs in the RHS with the load temporary while pre-evaluating unrelated expressions, gimplifies the address, emits the load, gimplifies the new RHS, then emits the store. Capture forms leave `*expr_p` as the captured value and set need-value flags on the load or store.

The central `gimplify_expr` loop strips useless conversions, delegates to language hooks, switches on `TREE_CODE`, and repeatedly rewrites until a stable GIMPLE-compatible form is reached. It manages internal pre/post queues, source-location annotation, fallback temporary creation, and statement-vs-value behavior. It dispatches to the OpenMP/OpenACC helpers in this chunk, to earlier helpers outside this chunk for ordinary expressions, and to transaction/va_arg/type-specific cases. Errors either null out top-level statements or propagate `GS_ERROR`.

`gimplify_body` and `gimplify_function_tree` form the outer pipeline: initialize SSA/gimplify contexts, unshare the body, gimplify parameters and saved tree, ensure one outer `GIMPLE_BIND`, splice parameter copies/cleanups, verify output, then install the GIMPLE body and optionally wrap it for instrumentation or TSan.

## State and Data Mutations

- Global/context state touched heavily: `gimplify_omp_ctxp`, `gimplify_ctxp`, `in_omp_construct`, `input_location`, `cfun`, `omp_resolved_variant_calls`, `asan_poisoned_variables`, and function properties such as `PROP_gimple_lva`/`PROP_gimple_any`.
- OpenMP contexts accumulate variable sharing flags with `omp_add_variable`, `omp_notice_variable`, `omp_is_private`, `combined_loop`, `distribute`, `in_for_exprs`, `loop_iter_var`, and defaultmap data.
- OMP clause chains are frequently mutated in place: clauses are inserted, removed, copied, reclassified, or split across generated constructs. Important examples include synthesized `linear`, `private`, `lastprivate`, `firstprivate`, `_CONDTEMP_`, `num_teams`, `thread_limit`, and reordered `use_device_*` clauses.
- Loop trees are mutated before GIMPLE emission: iterator decls may be replaced with temporaries, increments rewritten to `MODIFY_EXPR`, non-rectangular bound references retargeted, `OMP_LOOP` changed to `OMP_SIMD`, and transformed loops lowered to labels/gotos.
- `gimplify_expr` may overwrite `*expr_p` destructively, clear statements to `NULL_TREE`, append internal post-effects to pre-effects, and create temporaries or `MEM_REF` wrappers based on fallback requirements.
- Type nodes are updated by `gimplify_type_sizes`: main variants are marked `TYPE_SIZES_GIMPLIFIED`, size fields are replaced with gimplified decls/constants, and the results are copied to variants.
- Function trees are consumed: `DECL_SAVED_TREE` is cleared after body gimplification, and `gimple_set_body` installs the new GIMPLE sequence.

## Dependencies

This chunk depends on many earlier helpers and GCC subsystems:

- Earlier gimplify helpers: `gimplify_scan_omp_clauses`, `gimplify_adjust_omp_clauses`, `gimplify_and_add`, `gimplify_and_return_first`, `gimplify_stmt`, `gimplify_bind_expr`, `gimplify_call_expr`, `gimplify_modify_expr`, `gimplify_cond_expr`, `gimplify_target_expr`, `gimplify_self_mod_expr`, `gimplify_decl_expr`, `gimplify_statement_list`, `gimplify_save_expr`, `get_initialized_tmp_var`, `get_formal_tmp_var`, and many other dispatch targets referenced but not defined here.
- OpenMP/OpenACC tree and clause APIs/macros: `OMP_FOR_*`, `OMP_CLAUSE_*`, `OMP_TARGET_*`, `OMP_TEAMS_*`, `OMP_DISPATCH_*`, `TREE_VEC_*`, `TREE_OPERAND`, `TREE_CODE`, `TREE_SET_CODE`, and related flags.
- GIMPLE builders: `gimple_build_omp_for`, `gimple_build_omp_task`, `gimple_build_omp_target`, `gimple_build_omp_sections`, `gimple_build_omp_ordered`, `gimple_build_transaction`, `gimple_build_try`, `gimple_build_bind`, `gimple_build_call`, `gimple_build_cond`, `gimple_build_label`, and `gimple_build_goto`.
- Tree walking/copying utilities: `walk_tree`, `walk_tree_without_duplicates`, `copy_tree_body_r`, `copy_body_data`, `unshare_expr`, and `copy_node`.
- OpenMP semantic helpers: `omp_maybe_apply_loop_xforms`, `omp_loop_number_of_iterations`, `omp_find_clause`, `omp_extract_for_data`, `omp_declare_variant_candidates`, `omp_get_dynamic_candidates`, `omp_dynamic_cond`, `omp_get_construct_context`, and variant/metadirective helpers.
- Diagnostics and verification: `error_at`, `warning_at`, `inform`, `gcc_assert`, `gcc_unreachable`, `verify_gimple_in_seq`, and sanitizer helpers.
- Target and builtin interfaces: `builtin_decl_explicit`, `builtin_decl_implicit`, `targetm.canonical_va_list_type`, `BUILT_IN_GOMP_*`, `BUILT_IN_OMP_*`, `IFN_*`, and profiling instrumentation builtins.

## Risks and Edge Cases

- The chunk relies on in-place mutation of shared tree and clause structures. Missing `copy_node`/`unshare_expr` in wrapper generation could alias state between inner and outer generated constructs.
- `gimplify_omp_for` has many coupled conditions around combined constructs, taskloop splitting, non-rectangular loops, `collapse`, `tile`, `allocate`, and iterator temporaries. Regressions here can produce invalid data-sharing clauses or incorrect final loop values.
- `gimplify_omp_loop` rewrites a generic `loop` into several different constructs. Clause copying must preserve reduction initializer/merge semantics while avoiding stale decl contexts.
- `goa_stabilize_expr` uses a bounded recursive walk with special cases for `TARGET_EXPR`, `COMPOUND_EXPR`, `COND_EXPR`, `BIT_INSERT_EXPR`, `BUILT_IN_CLEAR_PADDING`, and `BUILT_IN_MEMCMP`. Incorrect lhs detection can duplicate side effects or fail atomic capture semantics.
- Target teams optimization moves selected expressions outside the target context only if `computable_teams_clause` proves them host-computable. The proof depends on current OpenMP data-sharing context and defaultmap flags.
- `gimplify_omp_dispatch` manually deletes the OMP dispatch context instead of using normal clause adjustment, so clause removal and context teardown need to remain synchronized with `gimplify_scan_omp_clauses`.
- `gimplify_expr` is a central dispatcher with many invariants around fallback flags, postqueue handling, location annotation, and statement cleanup. A helper returning an unexpected status or leaving an invalid tree can trigger checking failures far from the original case.
- Function instrumentation wraps already-gimplified bodies in additional bind/try structures. It must keep current function state, trampoline avoidance, and exclusion filtering correct.
- `gimplify_type_sizes` marks types as gimplified to avoid recursion; doing so too early or with partially gimplified expressions can propagate bad size fields to all variants.

## Unresolved Cross-Chunk References

- The beginning of `gimplify_omp_task` is outside this chunk; only its final validation/body-lowering/build path is visible here.
- Many ordinary-expression gimplifiers called by `gimplify_expr` are defined earlier in `gimplify.cc`; their exact contracts are assumed from names and call patterns in this chunk.
- `gimplify_scan_omp_clauses`, `gimplify_adjust_omp_clauses`, OpenMP data-sharing flag definitions, and context creation/deletion helpers are outside this line range but are essential to the meaning of most OpenMP paths here.
- Loop-transform helpers such as `find_combined_omp_for`, `omp_maybe_apply_loop_xforms`, and `omp_loop_number_of_iterations` are referenced but not defined in the visible chunk.
- OpenMP metadirective/variant candidate selection helpers and late `OMP_NEXT_VARIANT` lowering are external; this chunk only builds the intermediate control structure and marks the function for later resolution.
- Runtime and lowerer expectations for generated `GIMPLE_OMP_*`, `IFN_*`, and `GOMP_MAP_*` forms are downstream of this chunk.
