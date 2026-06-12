# Chunk Research: chunk_a015a95ef21b_0002

Source path: `sources/gcc/gcc/gimplify.cc`
Line range: 8249-16673

## Scope Summary

This chunk covers the tail of cleanup-point gimplification, `TARGET_EXPR` lowering, the core OpenMP/OpenACC gimplification context machinery for variable notices and clause scanning, OpenMP iterator/depend lowering, target map-clause dependency and sibling-list rewriting, implicit mapper expansion, clause adjustment, OpenACC cache/declare lowering, OpenMP construct-context queries, and the complete `gimplify_omp_parallel` plus the beginning of `gimplify_omp_task`.

The chunk starts inside a function body before `gimple_push_cleanup` and ends inside `gimplify_omp_task`, so both boundaries depend on adjacent chunks.

## APIs and Local Entry Points

- Cleanup and target temporaries:
  - The opening block, lines 8249-8322, is the tail of cleanup-point processing. It gimplifies the cleanup-point operand, scans the resulting `gimple_seq` for `GIMPLE_WITH_CLEANUP_EXPR`, and rewrites those markers into either direct cleanup statements or nested `GIMPLE_TRY_{FINALLY,CATCH}` regions.
  - `gimple_push_cleanup` (8331-8398) creates `GIMPLE_WITH_CLEANUP_EXPR` markers. In conditional contexts it may synthesize a boolean guard variable so the cleanup only runs if initialization happened.
  - `gimplify_target_expr` (8403-8522) lowers a `TARGET_EXPR` into initialization statements for the target slot, handles VLA target slots, auto-init, stack clobber cleanup, AddressSanitizer use-after-scope poisoning/unpoisoning, and `TARGET_EXPR_CLEANUP`.
  - `gimplify_stmt` (8533-8540) is a small public wrapper that gimplifies a tree in statement context and reports whether the sequence grew.

- OpenMP/OpenACC variable bookkeeping:
  - `omp_firstprivatize_variable`, `omp_firstprivatize_type_sizes`, and `omp_add_variable` (8547-8791) populate `gimplify_omp_ctx::variables` with `GOVD_*` data-sharing/mapping flags, including VLA replacement pointer handling, type-size dependencies, target defaultmap behavior, and OpenACC reduction propagation to enclosing compute constructs.
  - `omp_notice_threadprivate_variable`, `device_resident_p`, `is_oacc_declared`, `omp_default_clause`, `oacc_region_type_name`, `oacc_default_clause`, and `omp_notice_variable` (8799-9447) implement use-site classification of variables in nested OpenMP/OpenACC contexts. They diagnose illegal threadprivate use in target/order-concurrent/untied-task regions, apply OpenMP default clauses, apply OpenACC data defaults, verify mappability, and recursively propagate notices outward unless local/private semantics stop propagation.
  - `omp_is_private` and `omp_check_private` (9453-9570) validate or query privacy in enclosing contexts, used for iteration variables, copyprivate, and non-private checks.

- OpenMP iterator and depend lowering:
  - `gimplify_omp_affinity` (9596-9709) effectively ignores affinity clauses after preserving side effects: it gimplifies iterator bounds, emits small iterator loops/binds for locator expressions, and clears processed iterator values to `null_pointer_node`.
  - `compute_omp_iterator_count` and `build_omp_iterator_loop` (9715-9858) compute the product of iterator trip counts and build nested tree-level loops for iterator clauses.
  - `remove_unused_omp_iterator_vars`, `build_omp_iterators_loops`, `enter_omp_iterator_loop_context`, and `exit_omp_iterator_loop_context` (9915-10225) clone/remap iterator variables, build shared iterator expansion loops, attach extra iterator metadata, and temporarily enter nested bind contexts while gimplifying clause operands inside those loops.
  - `gimplify_omp_depend` (10232-10585) lowers depend clauses with iterators into a runtime dependency array. It counts dependency classes, allocates a temporary array, emits iterator loops to fill it, adds a trap sanity check for counter mismatches, and prepends an `OMP_CLAUSE_DEPEND_LAST` clause pointing at the array.

- Target mapping-group machinery:
  - `omp_mapping_group` and helpers (10589-11917) classify map-clause groups, find base pointers and attach targets, gather/index/reindex mapping groups, detect containing-struct mappings, topologically sort groups by base-pointer dependencies, segregate present/to-from/alloc-release-delete groups, and reorder the actual clause chain.
  - `omp_resolve_clause_dependencies` and `oacc_resolve_clause_dependencies` (11950-12250) rewrite or delete conflicting map groups before sibling-list construction. OpenMP handling covers firstprivate pointer/reference interactions, attach/detach transformations, zero-length array-section attachment, whole-struct redundancy, and base-pointer mapping conversion to `GOMP_MAP_ALLOC`. OpenACC handling is narrower, mainly duplicate component diagnostics and redundant whole-struct/component removal.
  - Sibling-list helpers and `omp_accumulate_sibling_list`/`omp_build_struct_sibling_lists` (12255-13396) create and maintain `GOMP_MAP_STRUCT` or `GOMP_MAP_STRUCT_UNORD` groups for mapped struct members. They sort or splice component mappings by offset, synthesize alloc/release/attach nodes for pointer-like members, handle Fortran descriptors, reprocess nested struct bases, remove deleted map nodes, and move/rebias attach nodes when needed.
  - Mapper instantiation helpers `remap_mapper_decl_1`, `omp_mapper_copy_decl`, `omp_instantiate_mapper`, and `omp_instantiate_implicit_mappers` (13407-13616) expand user-defined OpenMP mappers into concrete map clauses, remapping the mapper dummy variable to the actual expression and recursively expanding nested implicit mappers when supported.

- Clause scan and adjustment:
  - `gimplify_scan_omp_clauses` (13622-15038) is the first clause pass. It creates a new `gimplify_omp_ctx`, initializes target defaults, optionally gathers mapping groups, validates target operand types, gimplifies clause operands that must be values/lvalues early, records variables with `GOVD_*` flags, handles iterator/depend/affinity clauses, processes reductions/linear/lastprivate side sequences, records implicit mappers, and removes clauses that should not survive scanning.
  - `omp_shared_to_firstprivate_optimizable_decl_p`, `omp_mark_stores`, `omp_find_stores_op`, and `omp_find_stores_stmt` (15044-15156) support the shared-to-firstprivate optimization by detecting stores to eligible shared scalars in bodies or nested pre-bodies.
  - `gimplify_adjust_omp_clauses_1` and `gimplify_adjust_omp_clauses` (15168-16377) are the second pass. They instantiate implicit mapper clauses, resolve/rebuild/sort target map groups, remove unused explicit clauses, normalize present map kinds, gimplify map sizes and lvalues, convert attach/detach by directive kind, move target attach nodes to the end, add implicit private/shared/firstprivate/map clauses from context variables, mark readonly shared clauses, check inscan/linear incompatibilities, and finally pop/delete the OpenMP context.

- Public/query and construct-specific lowering in this chunk:
  - `omp_has_novariants`, `omp_has_nocontext`, and `omp_get_construct_context` (16382-16496) inspect current OpenMP contexts for dispatch variant decisions and construct trait selector generation.
  - `gimplify_oacc_cache` (16501-16513) scans and adjusts OpenACC cache clauses, then removes the tree expression because the result is currently only side-effect processing.
  - `gimplify_oacc_declare_1` and `gimplify_oacc_declare` (16520-16623) split OpenACC declare map kinds into entry/exit handling, mark declared variables with the `oacc declare target` attribute, remember local-function exit clauses in `oacc_declare_returns`, and emit a `GIMPLE_OMP_TARGET` with `GF_OMP_TARGET_KIND_OACC_DECLARE`.
  - `gimplify_omp_parallel` (16631-16660) scans clauses, gimplifies the body in a nested context, adjusts clauses with body store information, and emits `gimple_build_omp_parallel`.
  - `gimplify_omp_task` starts at line 16668 but continues beyond this chunk.

## Control Flow

The cleanup path uses temporary `gimplify_ctxp` state. Cleanup-point processing saves `conditions`, `conditional_cleanups`, and `in_cleanup_point_expr`, resets them while gimplifying the wrapped body, then restores the outer values before resolving `GIMPLE_WITH_CLEANUP_EXPR` nodes. Conditional cleanups created by `gimple_push_cleanup` flow through `gimplify_ctxp->conditional_cleanups`; unconditional cleanups are appended to the active pre-sequence.

The OpenMP/OpenACC path is explicitly two-phase. `gimplify_scan_omp_clauses` creates and installs a context, records explicit clauses and early side effects, and leaves context state in `gimplify_omp_ctxp`. The body is gimplified by the construct-specific caller. `gimplify_adjust_omp_clauses` then uses the scanned context plus optional body store walk to rewrite the final clause list, add implicit clauses, and delete the context.

Target mapping control flow has several nested stages: gather map groups from the clause chain, index groups by base expressions, resolve group dependencies, build struct sibling lists, rebuild/reindex after list mutation, topologically sort by base-pointer dependencies, segregate by map kind, and physically reorder the original clause list. Struct sibling-list construction may push new groups into the vector and rebuild the group map when nested reprocessing invalidates pointers.

Iterator clauses use either count-only lowering or loop-body insertion. Depend clauses with iterators are converted to a dependency array before the original depend clauses are removed or retained according to `gimplify_omp_depend`'s return value. Map/to/from clauses with iterators use the `enter_omp_iterator_loop_context`/`exit_omp_iterator_loop_context` pair so clause operand gimplification lands in the generated iterator loop body.

## State and Data Structures

- Global/current state:
  - `gimplify_ctxp` is mutated for cleanup-point depth, conditional cleanup lists, `into_ssa`, bind stacks, and ASan/temporary handling.
  - `gimplify_omp_ctxp` is the active OpenMP/OpenACC context stack. Many helpers temporarily switch it to `ctx->outer_context` while gimplifying expressions that must be evaluated outside the current region.
  - `current_function_decl`, `cfun`, `g`, `oacc_declare_returns`, and flags such as `flag_auto_var_init`, `flag_stack_reuse`, `asan_poisoned_variables`, and `ENABLE_OFFLOADING` affect behavior.

- Key per-context state:
  - `gimplify_omp_ctx::variables` maps decls to `GOVD_*` bit flags such as `GOVD_PRIVATE`, `GOVD_SHARED`, `GOVD_FIRSTPRIVATE`, `GOVD_MAP`, `GOVD_REDUCTION`, `GOVD_SEEN`, `GOVD_EXPLICIT`, `GOVD_WRITTEN`, and map modifiers.
  - `defaultmap[]`, `default_kind`, `implicit_mappers`, `privatized_types`, `clauses`, `has_depend`, `order_concurrent`, `combined_loop`, `distribute`, `add_safelen1`, and `target_firstprivatize_array_bases` drive scan and adjust decisions.

- Mapping state:
  - `omp_mapping_group` stores a start pointer into the clause chain, an end node, DFS mark, deletion/reprocessing/fragility flags, sibling collision chain, and sorted `next` chain.
  - `tree_operand_hash_no_se` is used for expression-keyed maps that should compare operands with `operand_equal_p`.
  - Struct sibling building uses `hash_map<tree_operand_hash, tree> *struct_map_to_clause`, temporary `added_nodes`, `pre_hwm_groups`, and `omp_addr_tokenizer` token vectors.

## Dependencies

This chunk depends heavily on GCC tree/GIMPLE APIs: `tree`, `gimple_seq`, `gimple_stmt_iterator`, `gassign`, `gtry`, `gbind`, `gomp_target`, `splay_tree`, `hash_map`, `hash_set`, `auto_vec`, `vec`, `build_omp_clause`, `gimplify_expr`, `gimplify_and_add`, `gimple_build_*`, `walk_tree`, `walk_gimple_seq`, and tree-folding helpers.

OpenMP/OpenACC semantics come from tree codes and flags defined outside this chunk, including `OMP_CLAUSE_*`, `GOMP_MAP_*`, `ORT_*`, `GOVD_*`, `GF_OMP_TARGET_KIND_*`, `OMP_TRAIT_*`, and lang hooks under `lang_hooks.decls` and `lang_hooks.types`.

The mapping machinery depends on `omp_addr_tokenizer` helpers such as `omp_parse_expr`, `omp_access_chain_p`, token kinds, and access-method classifications. Those helpers are not defined in this chunk.

Diagnostics and target checks use external APIs such as `verify_type_context`, `omp_mappable_type`, `error_at`, `warning_at`, `sorry_at`, `inform`, `internal_error`, `gcc_assert`, and `gcc_unreachable`.

## Risks and Edge Cases

- Clause-chain mutation is pointer-sensitive. Many helpers store pointers into `OMP_CLAUSE_CHAIN` fields, then splice, delete, append, or reorder nodes. The code explicitly rebuilds maps after vector growth or list mutation, but stale `grp_start` pointers remain a central correctness risk.
- Map dependency logic has many special cases for references to pointers, zero-length array sections, Fortran descriptors, `GOMP_MAP_ATTACH_DETACH`, and whole-struct/component overlap. Small changes can affect libgomp attach/detach ordering or bias calculations.
- `gimplify_omp_depend` emits runtime trap checks for dependency-array fill counters. Counter/index bugs would become compiler-generated traps in user code.
- Several paths temporarily change `gimplify_omp_ctxp` or `gimplify_ctxp->into_ssa`; missing restoration would corrupt later gimplification.
- Mapper expansion explicitly rejects iterator-using mapper clauses and non-unit array sections with nested mappers. Those are known unsupported areas, not just incidental failures.
- Some comments mark imperfect handling or FIXME areas: VLA `TARGET_EXPR` size correctness, parser artifacts around bare attach/detach, MEM_REF versus INDIRECT_REF hashing workarounds, and lambda/member `DECL_VALUE_EXPR` struct-access prediction.
- Diagnostics and removal behavior are mixed: some invalid clauses are removed after an error, while other cases rewrite flags and continue. This makes error-recovery behavior sensitive to exact flag combinations.

## Unresolved Cross-Chunk References

- The chunk starts mid-function. The function signature, setup before line 8249, and the caller contract for the cleanup-point tail are in the previous chunk.
- `gimplify_omp_task` starts at line 16668 and continues in the next chunk; this report only covers its declaration and initial locals.
- Many callers of `gimplify_scan_omp_clauses` and `gimplify_adjust_omp_clauses` appear after this chunk, including `gimplify_omp_task`, loop, teams, target, dispatch, and other OpenMP construct lowerers.
- The definitions of `new_omp_context`, `delete_omp_context`, `gimple_conditional_context`, `voidify_wrapper_expr`, `gimplify_cleanup_point_expr`'s opening logic, `omp_remove_duplicate_maps`, `omp_addr_tokenizer`, `omp_privatize_by_reference`, `omp_member_access_dummy_var`, and several ASan/auto-init helpers are outside this line range.
- Front-end and lowering contracts referenced here are external: `c-omp.cc:c_omp_adjust_map_clauses`, `omp-low.cc` handling of struct/attach nodes, `libgomp/target.c` attach/detach ordering, and language hooks for predetermined sharing, mapper extraction, array-section mapping, and clause finishing.
