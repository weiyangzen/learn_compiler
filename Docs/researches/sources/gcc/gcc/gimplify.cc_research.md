# Research: sources/gcc/gcc/gimplify.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_669afa0fcdab_0001: lines 1-8248
- chunk_a015a95ef21b_0002: lines 8249-16673
- chunk_ddca5e52593d_0003: lines 16674-22107

## Synthesized Findings

### chunk_669afa0fcdab_0001 lines 1-8248

# Chunk Research: chunk_669afa0fcdab_0001

Source path: `sources/gcc/gcc/gimplify.cc`
Line range: 1-8248

## Scope and Role

This chunk begins GCC's tree gimplifier, the pass that lowers GENERIC tree expressions and statements into GIMPLE statement sequences. It covers the file prologue and dependencies, core gimplification context objects, temporary-variable management, BIND/DECL/RETURN/LOOP/SWITCH/COND/CALL/MODIFY/ASM lowering, constructor expansion, condition-coverage tagging, sanitizer lifetime instrumentation, OpenMP/OpenACC state hooks that affect normal lowering, and the start of cleanup-point handling.

The chunk is not a complete view of `gimplify.cc`: it stops on the `gimplify_cleanup_point_expr` function header at line 8248. Later cleanup handling, target expressions, OpenMP clause/body lowering, the central `gimplify_expr` dispatcher, function-body entry points, variadic handling, and hash helpers continue in later chunks.

## Visible APIs and Entry Points

- Public or externally visible helpers defined here include `free_gimplify_stack`, `push_gimplify_context`, `pop_gimplify_context`, `gimple_current_bind_expr`, `gimple_bind_expr_stack`, `gimplify_and_add`, `get_formal_tmp_var`, `get_initialized_tmp_var`, `declare_vars`, `gimple_add_tmp_var_fn`, `gimple_add_tmp_var`, `voidify_wrapper_expr`, `build_and_jump`, `gimplify_self_mod_expr`, `gimplify_arg`, `gimplify_variant_call_expr`, `gimple_boolify`, `generic_expr_could_trap_p`, `rhs_predicate_for`, and helpers local to assignment/constructor lowering.
- Major static lowering routines visible in this chunk include `gimplify_bind_expr`, `gimplify_return_expr`, `gimplify_vla_decl`, `gimplify_decl_expr`, `gimplify_loop_expr`, `gimplify_statement_list`, `gimplify_switch_expr`, `gimplify_label_expr`, `gimplify_case_label_expr`, `gimplify_exit_expr`, `gimplify_conversion`, `gimplify_var_or_parm_decl`, `gimplify_compound_lval`, `gimplify_call_expr`, `gimplify_cond_expr`, `gimplify_modify_expr`, `gimplify_variable_sized_compare`, `gimplify_scalar_mode_aggregate_compare`, `gimplify_compound_expr`, `gimplify_save_expr`, `gimplify_addr_expr`, and `gimplify_asm_expr`.
- The chunk declares but does not define the main recursive dispatcher `gimplify_expr`, `gimplify_stmt`, `gimplify_type_sizes`, `gimplify_one_sizepos`, `gimplify_assign`, `gimplify_body`, and many OpenMP helpers implemented later in this file or elsewhere.
- Condition-coverage APIs in this chunk allocate per-tree discriminators with `next_cond_uid`, reset the uid counter, record tree-level condition uid associations before lowering, and later attach uid metadata to emitted `gcond` statements through `cfun->cond_uids`.
- OpenMP/OpenACC APIs visible here include `new_omp_context`, `delete_omp_context`, context state, variable flag enums, early OpenMP allocation handling in bind expressions, `declare variant` call expansion, and `dispatch` argument transformations. Most clause scanning and region emission are only referenced.
- Sanitizer and auto-initialization helpers visible here emit `IFN_ASAN_MARK`, `IFN_DEFERRED_INIT`, and `__builtin_clear_padding` operations around local variable declarations, scope exits, switch bodies, and trivial auto-var-init diagnostics.

## Core State and Data Structures

- `gimplify_ctx` is the active per-gimplification context. It chains to an outer context and tracks the current `GIMPLE_BIND` stack, pending temporaries, conditional cleanups, exit and return temporaries, switch case labels, switch-live variables, formal temporary reuse table, condition nesting depth, and flags such as `into_ssa`, `allow_rhs_cond_expr`, `in_cleanup_point_expr`, `keep_stack`, `save_stack`, `in_switch_expr`, and `in_handler_expr`.
- `gimplify_omp_ctx` is the active OpenMP/OpenACC context. It chains to an outer context and owns the splay tree of variables, implicit mapper map, privatized type set, loop iterator vector, current clauses, source location, default sharing/defaultmap state, region type, tree code, and flags for combined loops, distribute, target array-base privatization, safelen insertion, order-concurrent, depend clauses, for-expression processing, and call-argument processing.
- File-global state includes `gimplify_ctxp`, `gimplify_omp_ctxp`, `in_omp_construct`, pooled `gimplify_ctx` objects, ASan poisoned variable set, OpenMP declare-variant resolved-call set, OpenACC declare-return map, and condition-coverage state (`nextconduid`, `cond_uids`).
- Temporary management distinguishes formal reusable temporaries from ordinary initialized temporaries. `lookup_tmp_var` uses a hash table keyed by expression value when optimizing and when the expression has no side effects; otherwise it allocates fresh decls. `internal_get_tmp_var` can create SSA names when `into_ssa` is active and the type is gimple-register-compatible.
- Binding state is explicit. `gimple_add_tmp_var` records temporary declarations either in the active context's temp list, in current function vars, or directly into a nested function's body bind. It also marks local temporaries in nearby OpenMP contexts.
- Switch state uses `case_labels` plus optional `live_switch_vars`. It supports later switch label preprocessing, unreachable/fallthrough warnings, and sanitizer handling of variables live across switch labels.
- Constructor handling uses local analysis state (`gimplify_init_ctor_preeval_data`) to detect possible overlap between an aggregate initializer and the assignment destination before emitting clearing, memcpy/memset, loops, or per-field stores.
- Inline asm lowering uses `gimplify_reg_info` to track hard-register alternatives and clobbers across constraints, then builds `gasm` with vectors of input, output, clobber, and label operands.

## Control Flow

- Gimplification contexts are allocated from a small freelist. `push_gimplify_context` initializes SSA and RHS conditional policy; `pop_gimplify_context` asserts the bind stack is empty, moves accumulated temporaries either into a `GIMPLE_BIND` or the function's local vars, deletes the formal temporary hash table, and returns the context to the pool.
- `voidify_wrapper_expr` rewrites wrapper expressions that syntactically have a value, such as `BIND_EXPR`, `CLEANUP_POINT_EXPR`, `TRY_*`, `STATEMENT_LIST`, `COMPOUND_EXPR`, and `TRANSACTION_EXPR`, so their final value is assigned to a temporary and the wrapper itself becomes void. Many statement lowerers use this to preserve expression values while emitting statements.
- `gimplify_bind_expr` scans local declarations before lowering the bind body. It handles OpenMP `allocate` attributes, static locals inside target regions, local OpenMP variable bookkeeping, hard-register flags, body lowering into a `GIMPLE_BIND`, scope-exit clobbers, ASan re-poisoning, OpenACC declare-return clauses, and stack save/restore when VLAs and alloca interact. Cleanup statements are wrapped around the bind body with `GIMPLE_TRY_FINALLY`.
- `gimplify_return_expr` lowers returns by selecting the correct return object. Aggregate returns may return the `RESULT_DECL`; register returns use a shared return temporary; then the return assignment is gimplified before emitting `GIMPLE_RETURN`. Conditional-context early returns get a `PRED_TREE_EARLY_RETURN` predict statement.
- `gimplify_decl_expr` makes declaration effects explicit. It gimplifies variable-size type data, lowers VLAs to alloca-backed pointer indirection, inserts ASan unpoison operations, declares missed anonymous artificial variables, turns non-static initializers into `INIT_EXPR`, scans static initializers for forced labels, and inserts compiler auto-initialization and padding clearing when enabled.
- `gimplify_loop_expr` turns `LOOP_EXPR` into a start label, body, backedge goto, and optional exit label recorded via `gimplify_ctxp->exit_label`. `gimplify_exit_expr` rewrites an exit into a conditional goto to that exit label.
- `gimplify_statement_list` and `gimplify_compound_expr` flatten statement/compound expression sequences by gimplifying each earlier expression into the pre-sequence and leaving only the final value when one is requested.
- `gimplify_switch_expr` first gimplifies the switch condition, then lowers the body in a fresh case-label collection context. It warns about unreachable code and implicit fallthrough, expands `IFN_FALLTHROUGH`, preprocesses case labels, creates a default label if needed, builds a `GIMPLE_SWITCH`, and may wrap nested switch spans in a synthetic `GIMPLE_BIND` so fallthrough analysis can identify the switch extent.
- Fallthrough support is multi-phase: helpers find labels and previous fallthrough candidates, warn for implicit fallthrough between case labels, validate explicit `[[fallthrough]]`/`IFN_FALLTHROUGH`, and remove marker calls after diagnosis. Auto-var-init and ASan marker statements are specially skipped during these scans.
- `gimplify_compound_lval` lowers nested lvalues such as array, component, realpart, imagpart, and view-converted references. It records the reference chain, fills in variable low bounds/element sizes/field offsets, gimplifies the base as a minimal lvalue, forces addressability for unsupported register component refs, then gimplifies indices and offset operands from inner to outer while recalculating side effects.
- `gimplify_self_mod_expr` lowers pre/post increment and decrement. Postfix expressions save the old value in a temporary and emit the assignment before appending delayed post side effects; pointer increments use `POINTER_PLUS_EXPR`.
- `gimplify_call_expr` handles internal calls, builtin transformations, OpenMP `declare variant` and `dispatch`, function pointer and argument gimplification, static chains, return-value validation, call folding, special-call notification, and conversion to `GIMPLE_CALL` when the value is unused. Calls whose value is needed remain as gimplified `CALL_EXPR`s for `gimplify_modify_expr` to turn into call statements with an lhs.
- OpenMP `declare variant` expansion can either replace the callee directly, build nested `COND_EXPR`s for dynamic selectors, or emit a late variant dispatch construct using `OMP_NEXT_VARIANT`. Dispatch-specific transformations may append or create interop objects, call `GOMP_interop` for setup/cleanup, map host pointers through `omp_get_mapped_ptr`, and wrap calls in `TRY_FINALLY_EXPR` when cleanup is needed.
- Boolean condition lowering uses `gimple_boolify`, shortcut decomposition, and condition uid tagging. `shortcut_cond_expr` preserves `&&`, `||`, and conditional-expression short-circuit semantics with nested conditionals or gotos, reusing branch labels when arms are already gotos. `gimplify_cond_expr` turns value conditionals into temporary assignments in each arm or, when safe, keeps pure RHS conditionals; void conditionals become a `GIMPLE_COND` plus true/false labels and lowered arm sequences.
- `gimplify_modify_expr` is the central assignment path. It handles clobbers, empty variable-size constructors to memset, pointer conversions, constructor expansion, target-expression elision, conditional RHS pushdown, call return-slot optimization, wrapper pushdown, empty-type assignments, `WITH_SIZE_EXPR`, returns-twice dominance restrictions, variable-size `memcpy`/`memset`, complex part stores, debug-expression linking, volatile value preservation, and final `GIMPLE_ASSIGN` or `GIMPLE_CALL` emission.
- Constructor lowering chooses among static promotion, block copy from readonly data, whole-object clearing, per-element assignment, range loops, raw-data stores, complex expression construction, vector constructor preservation, and padding clearing for auto-initialized objects. It can pre-evaluate overlapping initializer elements before clearing the destination.
- `gimplify_addr_expr` canonicalizes address-taking. It removes `&*ptr` where valid, handles addresses of view conversions, marks declared builtins as implicit when referenced, gimplifies the operand as addressable, creates an extra temporary if needed, marks the final object addressable, rebuilds incomplete-type addresses, and recomputes address invariants.
- `gimplify_asm_expr` validates alternative counts across asm operands, records clobbered registers, parses output/input constraints, forces memory-only operands for addressable/incomplete/VLA-like types, gimplifies outputs as lvalues and inputs as values or lvalues depending on constraints, splits in/out operands into matching inputs, diagnoses duplicate hard-register-output lvalues, moves asm labels into vectors, and emits `gimple_build_asm_vec` if no errors occurred.
- The chunk ends immediately after the comment and signature for `gimplify_cleanup_point_expr`. Its body and how `GIMPLE_WITH_CLEANUP_EXPR` nodes become `GIMPLE_TRY_*` regions are not visible in the requested range.

## Dependencies

- This chunk depends on GCC core IR and pass infrastructure from headers such as `tree.h`, `gimple.h`, `gimplify.h`, `gimple-iterator.h`, `gimple-fold.h`, `tree-eh.h`, `tree-cfg.h`, `tree-ssa.h`, `tree-inline.h`, `fold-const.h`, `calls.h`, `builtins.h`, `langhooks.h`, `omp-general.h`, `omp-low.h`, `asan.h`, `dbgcnt.h`, `gimplify_reg_info.h`, and target/RTL headers.
- It relies heavily on global compiler state: `cfun`, `current_function_decl`, `input_location`, `errorcount`, `global_options` flags, `flag_openmp`, `flag_openacc`, `flag_auto_var_init`, `condition_coverage_flag`, `omp_requires_mask`, `offload_vars`, `omp_resolved_variant_calls`, `lang_hooks`, and target configuration macros.
- GIMPLE construction and mutation APIs are central: `gimple_build_*`, `gsi_*`, `gimple_seq_*`, `walk_gimple_seq`, `fold_stmt`, `gimple_call_set_lhs`, `notice_special_calls`, and `copy_warning`.
- Tree manipulation depends on folding, type, and declaration helpers such as `fold_build*`, `build_call_expr*`, `build_fold_addr_expr`, `TREE_*` macros, `DECL_*` macros, `TYPE_*` macros, `aggregate_value_p`, `needs_to_live_in_memory`, `is_gimple_*` predicates, `mark_addressable`, and `create_tmp_var`/`create_tmp_reg`.
- OpenMP/OpenACC behavior depends on clause constructors/accessors, `omp_declare_variant_candidates`, `omp_get_dynamic_candidates`, `omp_dynamic_cond`, `omp_get_construct_context`, `omp_find_clause`, `omp_privatize_by_reference`, builtins such as `GOMP_alloc`, `GOMP_free`, `GOMP_interop`, `omp_get_default_device`, and `omp_get_mapped_ptr`, plus later lowering passes that consume the emitted constructs.
- Sanitizer and hardening behavior depends on internal functions `IFN_ASAN_MARK`, `IFN_DEFERRED_INIT`, `IFN_FALLTHROUGH`, `IFN_ASSUME`, `IFN_VA_ARG`, builtins such as `__builtin_clear_padding`, and ASan/HWASan granularity constants.
- Inline asm handling depends on target register decoding and constraint parsing from the RTL/recognizer/output layer, including `decode_reg_name`, `parse_output_constraint`, `parse_input_constraint`, `MAX_RECOG_ALTERNATIVES`, and `gimplify_reg_info`.

## Risks and Invariants

- The context stack must remain balanced. `pop_gimplify_context` asserts the bind stack is empty; any path that pushes a bind or changes conditional-cleanup state without restoring it can corrupt later lowering.
- `voidify_wrapper_expr` mutates tree types and side-effect flags while walking to the last contained expression. Incorrect use can lose a value, incorrectly preserve one, or change wrapper semantics before cleanups are lowered.
- Temporary reuse is intentionally restricted. Reusing formal temporaries for side-effecting expressions or when not optimizing would change semantics or harm code generation; the reuse hash relies on expression equality from `gimplify_hasher`, implemented later.
- OpenMP variable bookkeeping is interleaved with ordinary local-decl and temporary handling. Missing an `omp_add_variable` or `omp_notice_variable` path can change data-sharing, privatization, mapping, or offload eligibility in later OpenMP lowering.
- `gimplify_bind_expr` has several fragile interactions: VLA stack save/restore, alloca lifetime, `omp allocate` insertion before declaration statements, Fortran-specific cleanup-list handling, ASan poisoning, OpenACC declare-return clauses, and scope-exit clobbers all compete for placement at block boundaries.
- Condition coverage depends on tree-level `COND_EXPR` uid maps surviving through shortcut decomposition until `gimplify_cond_expr` builds `gcond`s. Missing an association path can split one source boolean expression into unrelated coverage conditions.
- Switch warning code has to ignore generated statements from ASan, auto-var-init, debug markers, predictions, and vacuous-init gotos. New generated statements in switch bodies can create false `-Wswitch-unreachable` or `-Wimplicit-fallthrough` diagnostics if not skipped.
- Constructor pre-evaluation admits in comments that call/alias overlap analysis is conservative in some places and "completely broken" in one call-overlap case. Changes around aggregate initialization risk either wrong-code from clearing before reading or excessive temporary creation.
- `gimplify_modify_expr` relies on sequencing: RHS is generally gimplified before LHS for C++17-related ordering, but calls returning twice temporarily disable SSA generation for affected LHS lowering. Reordering this logic can create non-dominating SSA definitions.
- Return-slot optimization in assignment lowering must not expose NRV or address-escaped objects early. The `use_target` decision is deliberately conservative and tied to aggregate-return ABI behavior.
- `maybe_fold_stmt` deliberately avoids folding in OpenMP target/parallel/task and host teams contexts, and avoids folding builtins too early for diagnostics. Folding at the wrong point can introduce decl references not present in source or degrade diagnostics.
- Inline asm lowering must preserve constraint alternatives and lvalue identity. It diagnoses impossible memory/register constraints, but accepted duplicate non-hard-register outputs remain a compatibility compromise.
- Many paths use `gcc_assert` for invariants that front ends or earlier lowering are expected to satisfy, such as valid `RESULT_DECL` returns, populated constructor indices, known cleanup placement, complete asm constraints, and variable declaration visibility.

## Unresolved Cross-Chunk References

- Line 8248 is only the signature of `gimplify_cleanup_point_expr`; its body continues in chunk 2. The actual conversion of `GIMPLE_WITH_CLEANUP_EXPR` into `GIMPLE_TRY_FINALLY`/`GIMPLE_TRY_CATCH` and its final expression result behavior require the next chunk.
- `gimple_push_cleanup`, cleanup insertion sites, target-expression cleanup rules, `gimplify_target_expr`, and `gimplify_stmt` are after this chunk and are needed to complete the cleanup/lifetime model started here.
- The central `gimplify_expr` dispatcher is only forward-declared here. This chunk defines many case handlers, but the complete dispatch order, fallback handling, and recursion termination rules are in later lines.
- OpenMP/OpenACC variable and clause machinery is only partially visible. `omp_add_variable`, `omp_notice_variable`, clause scanning/adjustment, region lowering, `expand_late_variant_directive`, mapper instantiation, and most OMP construct gimplifiers continue in later chunks.
- `gimplify_type_sizes`, `gimplify_one_sizepos`, `gimplify_body`, `gimplify_function_tree`, `gimplify_assign`, and `gimplify_va_arg_expr` are referenced but implemented later; they determine how this chunk's helpers integrate with whole-function lowering.
- `gimplify_hasher::hash` and `gimplify_hasher::equal` are declared here but implemented at the end of the file, so the exact equality semantics for reusable formal temporaries are not visible in this chunk.
- OpenMP declare-variant dynamic expansion calls `expand_late_variant_directive`, declared here and implemented later; this chunk only shows how candidate calls are prepared.
- Later chunks are needed to explain how `asan_poisoned_variables`, `oacc_declare_returns`, `omp_resolved_variant_calls`, and `cond_uids` are initialized, reset, drained, or attached to final function state across complete function gimplification.


### chunk_a015a95ef21b_0002 lines 8249-16673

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


### chunk_ddca5e52593d_0003 lines 16674-22107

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

