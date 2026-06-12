# Research: sources/gcc/gcc/cp/semantics.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_deb43d6f2072_0001: lines 1-8540
- chunk_85ba96e0e180_0002: lines 8541-14998

## Synthesized Findings

### chunk_deb43d6f2072_0001 lines 1-8540

# Chunk Research: chunk_deb43d6f2072_0001

Source path: `sources/gcc/gcc/cp/semantics.cc`  
Line range: 1-8540

## Scope

This chunk is the opening 8,540 lines of GCC's C++ front-end semantic action file. It contains the parser-facing routines that turn parsed C++ constructs into GCC `tree` nodes, perform immediate or deferred semantic checks, maintain statement and binding-level state, and prepare selected constructs for later template substitution, genericization, or code generation.

The chunk begins with file includes and deferred access-checking machinery, then covers statement construction and finalization for most core C++ statements, expression finalizers for names, calls, member access, casts, compound literals, `typeof`, `offsetof`, template type syntax, and class member declarations. It also covers function expansion gating, named return value finalization, and the first large block of OpenMP/OpenACC semantic helpers. The chunk ends in the middle of `finish_omp_clauses`, so the final OpenMP clause cases, bitmap cleanup, clause removal mechanics, and return path are outside this range.

## APIs and Entry Points

- Deferred access APIs: `push_deferring_access_checks`, `reopen_deferring_access_checks`, `resume_deferring_access_checks`, `stop_deferring_access_checks`, `pop_deferring_access_checks`, `get_deferred_access_checks`, `pop_to_parent_deferring_access_checks`, `perform_access_checks`, `perform_deferred_access_checks`, and `perform_or_defer_access_check`.
- Access diagnostics: `enforce_access` checks a member access path immediately or defers it for template instantiation, while `get_class_access_diagnostic_decl` selects a better diagnostic source when private access came from a using-declaration or private base inheritance.
- Statement-list and scope APIs: `stmts_are_full_exprs_p`, `add_stmt`, `current_stmt_tree`, `maybe_cleanup_point_expr_void`, `add_decl_expr`, `do_pushlevel`, `do_poplevel`, `push_cleanup`, `begin_compound_stmt`, and `finish_compound_stmt`.
- Control-statement finalizers: `begin_if_stmt`, `finish_if_stmt_cond`, `finish_then_clause`, `begin_else_clause`, `finish_else_clause`, `finish_if_stmt`, while/do/for/range-for begin and finish routines, `finish_break_stmt`, `finish_continue_stmt`, `begin_switch_stmt`, `finish_switch_cond`, `finish_switch_stmt`, try/catch begin and finish routines, and handler parameter/body finalizers.
- Expression finalizers: `finish_expr_stmt`, `finish_goto_stmt`, `maybe_convert_cond`, `finish_asm_string_expression`, `finish_asm_stmt`, `finish_label_stmt`, `finish_label_decl`, `finish_mem_initializers`, `finish_parenthesized_expr`, `finish_non_static_data_member`, `check_accessibility_of_qualified_id`, `finish_qualified_id_expr`, `finish_call_expr`, `finish_increment_expr`, `finish_this_expr`, `finish_pseudo_destructor_expr`, `finish_unary_op_expr`, and `finish_compound_literal`.
- Name and type expression APIs: `perform_koenig_lookup`, `finish_id_expression`, `finish_typeof`, `finish_underlying_type`, `pack_index_element`, `calculate_direct_bases`, `calculate_bases`, `finish_bases`, and `finish_offsetof`.
- Template/class semantic APIs: `finish_template_type_parm`, `finish_template_template_parm`, `check_template_template_default_arg`, `begin_class_definition`, `finish_member_declaration`, `finish_template_decl`, `finish_template_type`, `finish_base_specifier`, `baselink_for_fns`, and `parsing_lambda_declarator`.
- Lambda and capture handling: `outer_automatic_var_p` and `process_outer_var_ref` detect and rewrite references to enclosing automatic variables, including contract-condition capture flags.
- Code generation preparation: `simplify_aggr_init_expr`, `emit_associated_thunks`, `expand_or_defer_fn_1`, `expand_or_defer_fn`, `finalize_nrv`, and helper walker `finalize_nrv_r`.
- OpenMP/OpenACC APIs in this chunk: `cxx_omp_create_clause_info`, `omp_privatize_field`, `handle_omp_array_sections`, `omp_reduction_id`, `omp_mapper_id`, `cxx_omp_mapper_lookup`, `cxx_omp_extract_mapper_directive`, `cxx_omp_map_array_section`, `cp_remove_omp_priv_cleanup_stmt`, `cp_check_omp_declare_reduction`, `finish_omp_reduction_clause`, `cp_check_omp_declare_mapper`, `finish_omp_declare_simd_methods`, `cp_finish_omp_clause_doacross_sink`, `cp_omp_finish_iterators`, `cp_oacc_check_attachments`, `cp_finish_omp_init_prefer_type`, and the first part of `finish_omp_clauses`.

## Control Flow

### Deferred Access Checking

The file starts by modeling access checking as a stack of `deferred_access` records. `push_deferring_access_checks` either increments `deferred_access_no_check` for no-check contexts or pushes a new stack element recording whether checks should be immediate or deferred. The matching pop functions restore the previous state, while `pop_to_parent_deferring_access_checks` either performs accumulated checks or merges unique checks into the parent frame.

`perform_or_defer_access_check` is the main caller-facing gate. It returns immediately when checking is disabled, asserts the access path is a `TREE_BINFO`, then either calls `enforce_access` immediately or records a unique `{binfo, decl, diag_decl, loc}` tuple in the active deferred vector. `perform_access_checks` later replays these checks with saved source locations.

`enforce_access` handles special inherited-constructor lookup, checks template context via `get_template_info`, defers failed checks for class/function templates when appropriate, and otherwise calls `accessible_p`. On failure it constructs diagnostics, optionally asks `get_parent_with_private_access` and `get_class_access_diagnostic_decl` for a better source declaration, records failures in `access_failure_info`, and returns false for non-error SFINAE-like callers.

### Statement Construction and Scope Finalization

Most statement begin/finish routines follow a consistent pattern:

1. A begin routine creates a front-end statement node with `build_stmt`, optionally adds it to `cur_stmt_list`, records a binding-level entity, and pushes a statement list or scope.
2. Intermediate condition or expression finishers convert, fold, warn, or wrap expressions while preserving template-dependent forms.
3. A finish routine pops statement lists and binding levels via `do_poplevel`, splices cleanup statements, fixes cleanup locations, and attaches the completed body back to the statement node.

`add_stmt` is central: it assigns locations to expression statements, records whether statements are full expressions, marks statement lists containing labels, and appends to `cur_stmt_list`. `do_pushlevel` pairs a statement list with `begin_scope` when full-expression tracking is active. `do_poplevel` calls `poplevel`, splices return-value cleanup, pops the statement list, propagates the closing-brace location into cleanups, and wraps non-template bodies in a `BIND_EXPR`.

Cleanup handling is explicit. `push_cleanup` emits a `CLEANUP_STMT` whose body is a new nested statement list. `set_cleanup_locs` recursively patches cleanup expression locations after a scope is closed, avoiding location loss through void conversions around constructor/destructor calls.

### Conditions, Loops, and Warnings

`maybe_convert_cond` strips and later restores chains of `ANNOTATE_EXPR` through `annotate_saver`, handles structured-binding condition TARGET_EXPR slots, verifies sequence points, warns about assignment used as truth value, converts references, and applies condition conversion.

Loops maintain an `infinite_loops` stack in `cp_function_chain`. `begin_maybe_infinite_loop` records whether the initial condition is definitely nonzero; `break_maybe_infinite_loop` marks the current loop as having an exit; `end_maybe_infinite_loop` can set `current_function_infinite_loop`. `finish_loop_cond` additionally detects trivially empty infinite loops, emits `std::is_constant_evaluated` tautological warnings, and can annotate conditions for `-ffinite-loops`.

`begin_cond` and `finish_cond` preserve condition declarations differently under templates. For condition declarations in `while` and `for`, `adjust_loop_decl_cond` moves declaration-preparation statements and cleanup depth metadata into `{WHILE,FOR}_COND_PREP`, and `finish_loop_cond_prep` later splits prep statements from the actual loop body.

Pragma-like loop controls (`ivdep`, `unroll`, `novector`) are represented as `ANNOTATE_EXPR` wrappers on loop conditions in `finish_while_stmt_cond`, `finish_do_stmt`, and `finish_for_cond`.

### Statement-Specific Paths

`finish_if_stmt_cond` converts the condition, warns about `std::is_constant_evaluated`, evaluates non-dependent `if constexpr` conditions to constants, and preserves original conditions under templates when needed. `finish_if_stmt` marks both constexpr branches as read to avoid unused diagnostics for branches that may not be instantiated.

`finish_switch_cond` performs integer or enum conversion, preserves the original enum type for bit-field handling, verifies packs and sequence points, pushes switch state, and opens the switch body list. `finish_switch_stmt` pops the body, pops switch state, and closes the condition scope.

Try/catch handling uses `TRY_BLOCK` and `HANDLER` nodes. Function try-blocks create an artificial outer compound scope for `__FUNCTION__` variables, toggle `in_function_try_handler`, and reuse normal handler sequence checking. `finish_handler_parms` either records template catch parameters or calls EH expansion helpers and emits `-Wcatch-value` diagnostics.

`finish_asm_stmt` validates extended asm strings, resolves symbolic operand names, parses constraints, normalizes lvalue operands, marks addressable memory operands, rejects register constraints and side effects at namespace scope, folds constant namespace-scope operands, and builds either a top-level asm finalized through `symtab` or an `ASM_EXPR` statement.

### Names, Calls, Members, and Templates

`finish_non_static_data_member` turns a `FIELD_DECL` into a member access expression. It creates or resolves a dummy object when the source did not include `.` or `->`, rejects invalid objectless uses outside unevaluated contexts, computes cv-qualified member types under templates, performs access checks in non-template code, honors qualifying scopes, and substitutes OpenMP privatized member dummies when active.

`finish_qualified_id_expr` decides whether a qualified name becomes an offset reference, a `this`-relative member access, a `SCOPE_REF` for templates, a TLS wrapper call, or a plain reference. It also handles `A::template` checking and class-template-without-arguments errors.

`finish_id_expression_1` is the high-level name-expression classifier. It handles failed lookup that may still be resolved by ADL, notes names used in class definitions, marks template type uses in unevaluated contexts, processes lambda captures for outer automatic variables, rejects parameter use outside function bodies, resolves template parameter objects, diagnoses non-expression names, class-template misuse, ambiguous base members, invalid integral constant expression names, TLS wrapper substitution, contract access constification, and member-function or field conversion to `this` access. `finish_id_expression` then adds a location wrapper when needed.

`perform_koenig_lookup` implements ADL for unqualified calls, preserving template-id arguments and rebuilding `TEMPLATE_ID_EXPR` when lookup succeeds. `finish_call_expr` handles dependent calls by building a minimal template call node and setting `KOENIG_LOOKUP_P`; non-dependent calls are routed through member-call, builtin, overloaded function, pseudo-destructor, class call-operator, or general `cp_build_function_call_vec` paths. It also emits warnings for suspicious `sizeof` memaccess, `calloc` argument transposition, and `memset` argument order, and in templates rebuilds a pruned call preserving the original overload form for instantiation.

`process_outer_var_ref` is the lambda capture path. It ignores most unevaluated uses, marks the declaration used, climbs nested lambda functions while default captures permit, defers parameter-pack captures in templates, rejects anonymous union member capture, creates default captures for id-expression processing, handles constant variables that need no capture, diagnoses non-captured variables, and records contract-only capture state when contracts are active.

### Types, Classes, and Declaration Finishing

`finish_compound_literal` handles C99 compound literals and C++ aggregate functional casts. It recurses for reference target types, accepts `void{}` under DR2351, performs placeholder/`auto{x}` deduction, preserves dependent template constructors, completes array bounds, reshapes and digests aggregate initialization, emits static temporaries for constant C99 array literals where possible, otherwise returns a TARGET_EXPR or rvalue.

`begin_class_definition` validates the class type, handles template-parameter-list errors, marks decimal library aggregate ABI details, rejects bad `TYPENAME_TYPE` definitions, creates fallback anonymous classes for recovery, handles redefinition while already being defined, applies `-fpack-struct`, resets interface data from file info, pushes class scope, and creates the self-reference declaration.

`finish_member_declaration` assigns access flags, propagates access to template results, sets member context, records anonymous aggregate backing fields, suppresses debug info for class-scope using-declarations, checks bare packs in fields, forces C++ linkage for class members, adds methods or class-level declarations, inserts fields/type decls into `TYPE_FIELDS` with ordering that preserves legacy lookup behavior, and records class template declaration lists.

Template-specific helpers finish type parameters, template-template parameters, default template-template arguments, constrained template-id scope entry (`fixup_template_type`), base specifiers, and `BASELINK` construction for member-function overload sets.

### Function Expansion and NRV

`expand_or_defer_fn_1` decides whether a finished function body should be handed to the call graph for expansion. It skips expansion while parsing templates, collects garbage at safe template boundaries, handles inline/implicit/friend-pseudo-template linkage decisions, marks selected inline functions as needed, clones constructor/destructor bodies, marks syntax-only bodies as written, and suppresses direct expansion of OpenMP declare-reduction functions.

`expand_or_defer_fn` finalizes accepted functions through `cgraph_node::finalize_function`, emits associated thunks, tracks nested function depth, and removes analyzed body state from immediate functions after finalization.

`finalize_nrv` implements named return value optimization by mapping the local return variable to the function `RESULT_DECL`. Its walker replaces references to the NRV variable, rewrites NRV returns, updates or guards cleanups so the returned object is not destroyed on normal return, clears retval sentinels on throwing cleanups, disables nested retval cleanup within NRV cleanup scope, and replaces the NRV `DECL_EXPR` with initialization of the result object.

### OpenMP and OpenACC Semantics

The OpenMP section begins with member privatization support. `omp_privatize_field` builds dummy variables for non-static data members used in clauses, records them in `omp_private_member_map`, and uses `DECL_VALUE_EXPR` to point at the real component access. `omp_note_field_privatization` records cases where a dummy variable does not need a `DECL_EXPR`.

`cp_omp_address_inspector` specializes the C OpenMP address inspector with C++ reference conversion, array-ref building, incomplete-type notes, and non-static member-function checks.

`handle_omp_array_sections_1` recursively validates nested `OMP_ARRAY_SECTION` expressions. It checks clause root validity, component access, threadprivate exclusions, dependent expressions, integral low bounds and lengths, negative and zero lengths, unknown array bounds, pointer sections requiring explicit length, non-contiguous sections, repeated low-bound evaluation via `cp_save_expr`, and pointer-to-member mapping limitations. `handle_omp_array_sections` then computes mapped size expressions, handles side effects, rewrites reduction array sections into `MEM_REF` arrays, expands map clauses through address tokenization, marks maybe-zero-length map sections, and can replace a clause with expanded mapping nodes.

OpenMP declare reduction support uses `omp_reduction_id` to mangle operator or named reductions, `omp_reduction_lookup` to find matching artificial reduction functions in current scope or base classes with ambiguity/access handling, `cp_check_omp_declare_reduction` to validate user-defined reduction bodies and allowed referenced variables, and `finish_omp_reduction_clause` to classify predefined reductions, construct array reduction MEM_REFs, find UDR bodies, clone combiner and initializer statements with `omp_out`, `omp_in`, `omp_priv`, and `omp_orig` remapped, and request constructors/destructors where class reductions need them.

Mapper support includes `omp_mapper_id`, `cxx_omp_mapper_lookup`, `cxx_omp_extract_mapper_directive`, `cxx_omp_map_array_section`, and `cp_check_omp_declare_mapper`. The visible checks require record/union/class mapper types, reject virtual base classes, ensure at least one map clause maps the mapper variable or a subobject, and reject declare mapper before C++11.

`finish_omp_clauses` starts the central clause validation pass. In the visible portion it removes duplicate maps for OpenMP, initializes duplicate-detection bitmaps, detects OpenACC async, tracks expanded clause groups and iterators, validates data-sharing clauses, reduction mixing between `inscan` and non-`inscan`, linear modifiers and step expressions, duplicate data/map conflicts, `this` restrictions, field privatization, condition-like clauses via `maybe_convert_cond`, numeric clauses for positivity/integrality, `num_teams` lower/upper consistency, schedule chunk validation, `safelen`/`simdlen`, async/wait, and the beginning of `thread_limit`. The switch continues beyond this chunk.

## State and Data Structures

- Deferred access state: `deferred_access_stack` is a GC vector of `{deferred_access_checks, deferring_access_checks_kind}` records; `deferred_access_no_check` is a nesting counter for no-check contexts.
- OpenMP member privatization state: `omp_private_member_map`, `omp_private_member_vec`, and `omp_private_member_ignore_next` coordinate FIELD_DECL-to-dummy-VAR_DECL mapping for non-static data members in OpenMP clauses.
- Statement state: `cur_stmt_list`, `stmt_list_stack`, `current_stmt_tree`, and `current_binding_level` are mutated by every begin/finish routine. Statement nodes carry full-expression, label, cleanup, scope, and body fields.
- Function state: `cfun`, `current_function_decl`, `cp_function_chain`, `current_function_infinite_loop`, `current_function_returns_abnormally`, `in_function_try_handler`, and `function_depth` influence loop warnings, returns, EH handling, template collection, and expansion.
- Template and parsing mode state: `processing_template_decl`, `in_template_context`, `current_template_parms`, `current_template_depth`, `processing_template_parmlist`, `cp_unevaluated_operand`, `processing_contract_condition`, and `processing_omp_trait_property_expr` determine whether checks are immediate, deferred, or encoded into dependent trees.
- Class/member state: `current_class_type`, `current_class_ptr`, `current_class_ref`, `current_access_specifier`, `class_binding_level`, and lambda closure metadata control member lookup, capture, access, and class declaration insertion.
- OpenMP clause state inside `finish_omp_clauses`: bitmaps such as `generic_head`, `firstprivate_head`, `lastprivate_head`, `aligned_head`, `map_head`, `map_field_head`, `map_firstprivate_head`, `oacc_reduction_head`, and `is_on_device_head` track duplicate or conflicting clause declarations. Boolean flags track seen clause families such as `copyprivate`, `ordered`, `schedule`, `allocate`, `detach`, `mergeable`, `target_in_reduction`, `num_tasks`, `partial`, and `init` variants.
- NRV state: `nrv_data` carries the local return variable, function result decl, visited set, simple-lifetime flag, and whether the walker is inside NRV cleanup.
- Temporary helper state: `annotate_saver` stores outer `ANNOTATE_EXPR` chains while condition conversion transforms the inner expression.

## Dependencies

- Core GCC tree infrastructure from included headers such as `cp-tree.h`, `tree-iterator.h`, `tree-inline.h`, `stmt.h`, `stor-layout.h`, `varasm.h`, `cgraph.h`, `gimplify.h`, `omp-general.h`, `gomp-constants.h`, `contracts.h`, and C-family headers.
- Name lookup, access, and overload helpers: `current_scope`, `get_template_info`, `accessible_p`, `lookup_base`, `strip_inheriting_ctors`, `context_for_name_lookup`, `lookup_fnfields`, `lookup_conversions`, `lookup_arg_dependent`, `lookup_name`, `lookup_qualified_name`, `adjust_result_of_qualified_name_lookup`, `finish_class_member_access_expr`, `build_new_method_call`, `build_new_function_call`, and `build_op_call`.
- Template/dependence helpers: `type_dependent_expression_p`, `instantiation_dependent_expression_p`, `dependent_type_p`, `any_type_dependent_arguments_p`, `uses_template_parms`, `instantiate_non_dependent_expr`, `lookup_template_class`, `equivalent_constraints`, `current_template_constraints`, `do_auto_deduction`, and pack diagnostics.
- Diagnostics and options: `warning_at`, `error_at`, `pedwarn`, `permerror`, `inform`, `sorry_at`, `auto_diagnostic_group`, warning flags, `tf_warning_or_error`, and OpenMP/OpenACC warning options.
- Code generation and middle-end interfaces: `cgraph_node::finalize_function`, `symtab->finalize_toplevel_asm`, `fold_build_cleanup_point_expr`, `fold_offsetof`, `walk_tree`, `copy_tree_body_r`, `build_call_array_loc`, `build_fold_addr_expr`, `MEM_REF`, `POINTER_PLUS_EXPR`, and gimplification-facing statement nodes.
- OpenMP C/C++ shared infrastructure: `c_omp_address_inspector`, `omp_parse_expr`, `omp_addr_tokenizer`, `omp_remove_duplicate_maps`, OpenMP clause accessors/macros, GOMP map kinds, interop runtime identifiers, and clause name tables.
- Exception and EH helpers: `expand_start_catch_block`, `expand_end_catch_block`, `check_handlers`, cleanup statement fields, throwing-cleanup state, and return-value cleanup sentinels.

## Risks and Edge Cases

- Deferred access checking depends on balanced push/pop calls and correct mode propagation. Missing a pop or merging duplicate checks incorrectly can either suppress required diagnostics or produce duplicate access errors at instantiation.
- Many begin/finish routines rely on exact parser call order. A misplaced `add_stmt`, `push_stmt_list`, `pop_stmt_list`, `begin_scope`, or `do_poplevel` can corrupt statement nesting, cleanup lifetime, debug blocks, or template-scope reconstruction.
- `adjust_loop_decl_cond` and `finish_loop_cond_prep` depend on nested `CLEANUP_STMT` shape and stack depth invariants. Structured bindings in loop conditions and cleanup depth metadata are especially fragile.
- Condition conversion must preserve outer `ANNOTATE_EXPR` wrappers while changing the inner type and side-effect flags. Losing annotations affects loop pragmas and maybe-infinite-loop metadata.
- `finish_call_expr` handles a broad matrix of dependent calls, ADL, member calls, overloaded builtins, pseudo-destructors, callable class objects, warnings, and template call reconstruction. Changes here can affect overload resolution timing and duplicate diagnostics during template instantiation.
- `finish_id_expression_1` is high risk because it ties together lookup recovery, lambda capture, parameter scope rules, integral constant expression restrictions, class member rewriting, contract conditions, TLS wrappers, and access checking.
- `process_outer_var_ref` has subtle lambda nesting behavior. It must distinguish id-expression capture from ODR-use checks, default capture availability, constant variables that do not need capture, dependent pack captures, and contract-only captures.
- `finish_compound_literal` crosses dialect boundaries: C99 compound literals, C++ aggregate initialization, C++23 `auto{x}`, void braced initialization, dependent templates, static array temporaries, array bound completion, and narrowing checks.
- `finalize_nrv_r` rewrites function bodies in place. Its cleanup and label handling must protect against gotos, throwing cleanups, and return-value sentinels, or the front end can destroy the return object on normal return or leak cleanups on exceptional exits.
- `simplify_aggr_init_expr` has ABI-sensitive paths for constructor return slots, addressable aggregate returns, and PCC static struct return conventions.
- OpenMP array-section handling is dense and clause-specific. Zero-length sections, implicit lengths, side-effecting low bounds, non-contiguous multidimensional slices, reductions, pointer types, reference types, and map expansion all have different rules.
- `finish_omp_reduction_clause` clones user-defined reduction bodies and remaps artificial variables. Incorrect addressability, static casts for base-class UDRs, or placeholder detection can produce invalid lowered OpenMP code.
- `finish_omp_clauses` uses many shared bitmaps for different meanings depending on region type. Because the visible chunk ends mid-switch, any reasoning about full duplicate cleanup or final clause ordering requires the next chunk.

## Unresolved Cross-Chunk References

- `finish_omp_clauses` continues past line 8540. The remainder of its switch cases, invalid-clause removal, bitmap cleanup, constructor/destructor clause-info finalization, OpenMP member privatization flush, and final returned clause list are outside this chunk.
- Some OpenMP flags initialized in the visible portion of `finish_omp_clauses` are not fully consumed before line 8540, including `ordered_seen`, `order_seen`, `allocate_seen`, `detach_seen`, `mergeable_seen`, `partial_seen`, `init_seen`, `init_use_destroy_seen`, `init_no_targetsync_clause`, and `depend_clause`.
- `omp_private_member_ignore_next` is declared in this chunk but its visible use is not complete here; later OpenMP clause processing likely consumes it with `omp_private_member_vec`.
- This chunk calls many parser and semantic helpers implemented elsewhere or later in the same file, including `finish_while_stmt_cond`, `finish_for_cond` callers, OpenMP construct finishers, coroutine/contract-specific helpers, and additional OpenMP clause handlers after the line range.
- `semantics.cc` has about 14,998 lines; this report covers only lines 1-8540 and should be merged with later chunk reports for a whole-file view.


### chunk_85ba96e0e180_0002 lines 8541-14998

# Chunk Research: chunk_85ba96e0e180_0002

Source path: `sources/gcc/gcc/cp/semantics.cc`
Line range: 8541-14998

## Scope

This chunk starts in the middle of `finish_omp_clauses` and continues through the end of the file. It covers late OpenMP/OpenACC clause validation, OpenMP target implicit mapping for `this`, lambdas, members, and mappers, OpenMP construct builders, loop canonicalization, OpenMP atomic/runtime helper emission, transaction expression construction, constexpr string extraction for `static_assert`, `decltype` semantics, builtin layout/member/string helpers, type-trait expression/type folding, fold-expression builders, and a few C++ builtins.

The chunk ends at the generated GC include `gt-cp-semantics.h`. Definitions before line 8541 supply the start of `finish_omp_clauses`, helper labels such as `handle_field_decl`, and many local state bitmaps used by the first clause pass.

## APIs And Entry Points

- `finish_omp_clauses` tail: validates OpenMP/OpenACC clause operands for numeric expressions, map/motion clauses, `depend`, `detach`, `allocate`, `uses_allocators`, device-pointer clauses, order clauses, interop clauses, and performs a second pass for type completeness, copy/default constructor, copy assignment, destructor, predetermined sharing, and cross-clause conflicts.
- OpenMP privatization mapping helpers: `push_omp_privatization_clauses`, `pop_omp_privatization_clauses`, `save_omp_privatization_clauses`, and `restore_omp_privatization_clauses` manage non-static data-member remapping state around statement lists and lambdas.
- OpenMP directive builders: `finish_omp_threadprivate`, `begin_omp_structured_block`, `finish_omp_structured_block`, `begin_omp_parallel`, `finish_oacc_data`, `finish_oacc_host_data`, `finish_omp_construct`, `finish_omp_target`, `finish_omp_parallel`, `begin_omp_task`, and `finish_omp_task`.
- OpenMP target mapping helpers: `omp_target_walk_data`, `finish_omp_target_clauses_r`, and `finish_omp_target_clauses` walk target bodies and synthesize implicit mapper-binding and map clauses.
- OpenMP loop helpers: `handle_omp_for_class_iterator`, `finish_omp_for`, `finish_omp_for_block_walker`, and `finish_omp_for_block`.
- OpenMP atomic and runtime directives: `finish_omp_atomic`, `finish_omp_barrier`, `finish_omp_depobj`, `finish_omp_flush`, `finish_omp_taskwait`, `finish_omp_taskyield`, `finish_omp_cancel`, and `finish_omp_cancellation_point`.
- Transactional memory: `begin_transaction_stmt`, `finish_transaction_stmt`, and `build_transaction_expr`.
- Static assertion constexpr-message support: `cexpr_str::type_check`, `cexpr_str::extract` overloads, and `finish_static_assert`.
- C++ semantic type helpers: `finish_decltype_type`, `is_this_parameter`, `is_object_parameter`, and `apply_deduced_return_type`.
- Builtin and trait helpers: `classtype_has_nothrow_assign_or_copy_p`, `pointer_interconvertible_base_of_p`, `fold_builtin_is_pointer_inverconvertible_with_class`, `fold_builtin_is_corresponding_member`, `fold_builtin_is_string_literal`, `trait_expr_value`, `finish_structured_binding_size`, `finish_trait_expr`, and `finish_trait_type`.
- Fold/builtin finishers: `finish_left_unary_fold_expr`, `finish_right_unary_fold_expr`, `finish_binary_fold_expr`, `finish_builtin_launder`, `cp_build_vec_convert`, `cp_build_bit_cast`, and `cp_check_pragma_unroll`.
- Decimal pragma stubs: `set_float_const_decimal64`, `clear_float_const_decimal64`, and `float_const_decimal64_p`.

## OpenMP Clause Validation

The visible `finish_omp_clauses` section is a large switch over `OMP_CLAUSE_CODE`. It normalizes expression operands with `mark_rvalue_use`, `maybe_constant_value`, `maybe_convert_cond`, and `fold_build_cleanup_point_expr`, removes invalid clauses by relinking `OMP_CLAUSE_CHAIN`, and records seen variables in bitmaps such as `aligned_head`, `generic_head`, `map_head`, `map_field_head`, `map_firstprivate_head`, `firstprivate_head`, `lastprivate_head`, `oacc_reduction_head`, and `is_on_device_head`.

Numeric clause cases enforce integral type and range rules for `schedule`, `simdlen`, `safelen`, `async`, `wait`, `thread_limit`, `device`, `dist_schedule`, `grainsize`, `priority`, `hint`, `filter`, `tile`, `sizes`, and `partial`. Positive or non-negative constants are either diagnosed as errors or replaced with conservative defaults such as `integer_one_node` or `integer_zero_node`.

Data and mapping cases perform duplicate detection, threadprivate rejection, mappable-type checks, lvalue checks, bit-field rejection, and special OpenACC/OpenMP behavior. `OMP_CLAUSE_MAP`, `TO`, `FROM`, and `_CACHE_` use `omp_addr_tokenizer`, `cp_omp_address_inspector`, `handle_omp_array_sections`, and `cp_oacc_check_attachments` to parse and expand map expressions. Expanded clause groups are removed as a unit via `grp_start_p`/`grp_sentinel` if any member is invalid.

Special clause cases include allocator-type checks against `omp_allocator_handle_t`, `uses_allocators` validation of predefined allocators, memspace and trait arrays, `depend` support for iterators and `omp_all_memory`, `detach` enforcing a single `omp_event_handle_t`, interop action-clause checks for `omp_interop_t`, and conflict checks such as `inbranch` versus `notinbranch`, `order` versus `ordered`, `full` versus `partial`, `nowait` versus `copyprivate`, `detach` versus `mergeable`, `grainsize` versus `num_tasks`, and `nogroup` versus reduction.

The second pass classifies clauses by required semantic operations: complete type, default constructor, copy constructor, copy assignment, destructor, and implicitly determined sharing. It calls `finish_omp_reduction_clause`, `require_complete_type`, `complete_type_or_else`, `cxx_omp_predetermined_sharing_1`, `cxx_omp_create_clause_info`, and related helpers. It also patches `simdlen` against `safelen`, clears `inscan` reductions when incompatible with `ordered`/`schedule`, marks target maps that participate in reductions, and verifies `allocate` clauses refer to explicit privatization clauses.

## OpenMP Target Mapping Flow

`finish_omp_target_clauses_r` walks a target body without duplicates. It ignores unevaluated `sizeof`/`alignof` operands and existing `OMP_CLAUSE` nodes, records aggregate types with declared mappers, notes `this` usage, records pointer-typed non-static members, tracks lambda closure variables accessed through `DECL_VALUE_EXPR`, suppresses locals from lambda-object mapping, and records non-local lambda objects.

`finish_omp_target_clauses` initializes that walk from current function state. Non-static member functions derive a dummy current object; lambda functions derive `current_closure` from `DECL_ARGUMENTS`. In non-template code it also builds `_MAPPER_BINDING_` clauses for discovered mapper functions and nested mappers.

After the walk, it synthesizes leading map clauses in reverse insertion order. It may create a closure-object copy, map `*this`, attach or firstprivate-map the `this` pointer, rewrite user-specified `map(*this)` or `map(*ptr/ref)` pairs to target closure/member expressions, map captured pointer variables as zero-length array sections, map captured references as tofrom plus always-pointer, map pointer/reference-to-pointer members, and map accessed lambda objects plus their pointer/reference fields.

`finish_omp_target` calls this synthesis outside templates, builds an `OMP_TARGET` node, marks `OMP_TARGET_COMBINED`, and then restricts map kinds to target-legal `to`, `from`, `tofrom`, `alloc`, firstprivate pointer/reference, pointer/attach variants, and present/always forms.

## OpenMP Loop And Runtime Flow

`handle_omp_for_class_iterator` lowers a class random-access iterator loop into an integral temporary loop. It validates the controlling predicate, computes `end - iter`, checks loop-IV use, canonicalizes increment expressions, creates temporaries for the synthetic IV and last value, rewrites pre-body/body to update the original iterator from the synthetic IV, and attaches lastprivate statements for iterator restoration.

`finish_omp_for` validates vectorized loop components for collapse/tile/sizes/ordered nests, extracts declarations from initializer expressions, preserves source locations, defers dependent loops as raw `OMP_FOR` nodes, handles class iterators, canonicalizes integral/pointer initializers, calls `c_finish_omp_for`, performs loop-IV checks, wraps cleanup points around side-effecting bounds/increments, fills missing SIMD linear steps, and adjusts `OMP_LOOP` lastprivate loop-IV clause info.

`finish_omp_for_block` repairs scoping for declarations introduced inside range-for lowering by moving selected variables from existing `BIND_EXPR` variable lists into a new `BIND_EXPR` around the `OMP_FOR` body.

`finish_omp_atomic` validates memory-expression identity for update/capture forms, delegates non-dependent lowering to `c_finish_omp_atomic`, and builds template-preserving `OMP_ATOMIC` trees when dependent. The barrier, flush, taskwait, taskyield, cancel, and cancellation-point helpers emit calls to GOMP/sync builtins using `finish_call_expr` and `finish_expr_stmt`; cancel helpers derive the construct mask from clauses and validate `if(cancel:)`.

## C++ Semantic Utilities

The transaction helpers build and finish `TRANSACTION_EXPR` nodes, gated by `flag_tm`, with relaxed/outer flags and optional `MUST_NOT_THROW_EXPR` wrapping.

`cexpr_str` accepts either a literal string or an object with `size()` and `data()` members. It validates conversions to `std::size_t` and `const char*` or `const char8_t*`, evaluates in normal or constexpr-context mode, extracts bytes from literals or array constructors, handles offsets, reports non-constant data, and translates execution/UTF-8 string bytes to the source charset.

`finish_static_assert` defers instantiation-dependent assertions, handles `consteval` blocks by evaluating once, contextually converts the condition to bool, folds it in manifestly constant-evaluated mode, extracts and reports constexpr messages on failure, diagnoses the failing logical clause, and suppresses `-Wreturn-type` after failed assertions in functions.

`finish_decltype_type` implements `decltype` in an unevaluated context. It rejects type arguments, preserves dependent forms as `DECLTYPE_TYPE`, instantiates non-dependent template expressions, resolves overloads and non-static member functions, implements id-expression/member-access rules including decomposition declarations, capture proxies, bit-fields, NTTP objects, and contract const wrappers, and implements non-id expression lvalue/xvalue reference rules with special lambda capture handling.

`apply_deduced_return_type` updates an auto function's return type, conversion-function name, postconditions, result declaration, result qualifiers, and cached aggregate-return flags in `DECL_STRUCT_FUNCTION`.

## Builtins And Type Traits

The pointer/member builtins implement C++ layout predicates. `pointer_interconvertible_base_of_p` requires non-union class types, standard-layout derived types, and unique derivation unless the types are the same. `fold_builtin_is_pointer_inverconvertible_with_class` checks a pointer-to-data-member argument, verifies the first non-static data-member rule, expands pointer-member constants, and folds offset-zero tests. `fold_builtin_is_corresponding_member` checks two pointer-to-data-member operands, complete standard-layout class bases, layout-compatible member types, common-initial-sequence recursion, anonymous aggregate handling, and emits runtime equality/range tests when offsets are not compile-time constants. `fold_builtin_is_string_literal` recognizes pointers to const character types ultimately addressing `STRING_CST`.

`trait_expr_value` centralizes boolean type-trait evaluation for trivial/nothrow operations, constructibility/assignability/destructibility, class layout properties, member/pointer/reference/object classification, invocability, base relationships, layout compatibility, structural type, temporary reference predicates, and template-argument deducibility. It delegates to helpers such as `is_xible`, `is_nothrow_xible`, `is_trivially_xible`, `is_convertible`, `build_invoke`, `expr_noexcept_p`, `layout_compatible_type_p`, and `type_targs_deducible_from`.

`check_trait_type` applies completeness rules that differ by trait family, including special handling for arrays of unknown bound, void, non-class types, and class-only checks. `same_type_ref_bind_p` avoids unnecessary completeness checks for direct same-type reference binding. `finish_trait_expr` creates dependent `TRAIT_EXPR` nodes in templates, handles rank/type-order/structured-binding-size directly, performs completeness validation, and otherwise wraps the boolean result with source location. `finish_trait_type` handles type-yielding traits such as add/remove reference, pointer, cv, extents, decay, type-pack element, and underlying type, or builds dependent `TRAIT_TYPE`.

## Fold Expressions And Builtins

The fold helpers build dependent unary and binary fold-expression trees. They require exactly one pack side for binary folds, wrap pack operands with `make_pack_expansion`, encode the operator as an integer node, preserve assignment-style operator state in `FOLD_EXPR_MODIFY_P`, and assign a dependent operator type.

`finish_builtin_launder` decays non-dependent arguments, enforces pointer-to-object type, preserves original arguments for templates, and emits an `IFN_LAUNDER` internal call. `cp_build_vec_convert` validates vector conversion via `c_build_vec_convert` when concrete and emits `IFN_VEC_CONVERT` in templates. `cp_build_bit_cast` enforces complete non-array trivially-copyable destination and source types, rejects consteval-only types, rejects size mismatch, builds `BIT_CAST_EXPR`, and wraps class destinations in a target expression outside templates. `cp_check_pragma_unroll` accepts dependent values, otherwise requires a non-negative integral constant below `USHRT_MAX`, normalizing zero to one.

## State And Data Dependencies

Important mutable compiler state in this chunk includes `processing_template_decl`, `current_function_decl`, `current_class_ptr`, `current_class_type`, `omp_private_member_ignore_next`, `omp_private_member_map`, `omp_private_member_vec`, current statement lists, and global diagnostics settings. OpenMP clause processing heavily mutates `OMP_CLAUSE_*` fields, `TREE_VEC_ELT` loop vectors, statement-list bodies, and bitmaps allocated from the bitmap obstacks.

The chunk depends on GCC tree APIs and C++ front-end helpers from earlier in this file and other units: `build_omp_clause`, `make_node`, `add_stmt`, `push_stmt_list`, `pop_stmt_list`, `c_finish_omp_for`, `c_finish_omp_atomic`, `c_finish_omp_depobj`, `cp_walk_tree_without_duplicates`, `cp_build_addr_expr`, `cp_build_indirect_ref`, `cxx_mark_addressable`, `cxx_omp_create_clause_info`, `finish_call_expr`, overload resolution helpers, constexpr evaluator helpers, type-completeness helpers, mapper lookup/extraction helpers, and C/OpenMP helpers from `omp-general.h`, `gomp-constants.h`, `memmodel.h`, and `c-family/c-pragma.h`.

## Risks And Edge Cases

- `finish_omp_clauses` removal logic is pointer-sensitive. For map expansion groups, deleting only one generated clause can confuse later dependency resolution, so `grp_start_p`/`grp_sentinel` must remain consistent when adding new map expansions.
- Many clause checks differ in template mode; invalid concrete expressions may be deferred when type-dependent. Changes must preserve `processing_template_decl` paths and avoid prematurely folding dependent operands.
- Map clause duplicate tracking is split across several bitmaps with OpenMP/OpenACC-specific exceptions. Small changes can produce false duplicate diagnostics or silently drop implicit maps.
- Target implicit mapping rewrites user clauses by assuming adjacent map pairs such as `map(*this)` followed by `GOMP_MAP_FIRSTPRIVATE_POINTER`. Any producer of different clause ordering could break those assertions.
- Lambda target mapping depends on `DECL_VALUE_EXPR` because closure fields may not be laid out during the walk. This is fragile around nested lambdas, captures, explicit object parameters, and template instantiation.
- Class-iterator loop lowering rewrites both loop vectors and user-visible iterator updates. It must keep constructor/destructor/copy semantics, lastprivate restoration, and ordered/collapse behavior aligned.
- `cexpr_str::extract` manages a buffer that may point to stack allocation, heap allocation, or libcpp-translated memory. Caller lifetimes and repeated extraction need care.
- `finish_decltype_type` has explicit FIXME notes around outer local variables in `decltype` inside lambdas and nested lambda handling, so related behavior is known incomplete.
- Trait checks intentionally vary completeness requirements by trait kind. Reusing `check_trait_type` with the wrong kind can turn valid SFINAE-friendly queries into hard errors.
- Builtin pointer-member layout helpers mix compile-time folding and runtime comparisons. Anonymous unions are explicitly diagnosed as not well defined in `__builtin_is_corresponding_member`.

## Unresolved Cross-Chunk References

- The beginning of `finish_omp_clauses`, local variable initialization, earlier switch cases, `handle_field_decl`, `check_dup_generic`, `check_dup_generic_t`, `move_implicit`, and `cxx_omp_finish_clause` are before this chunk.
- Helper implementations for map parsing and expansion are outside this range: `handle_omp_array_sections`, `cp_omp_address_inspector`, `omp_addr_tokenizer::omp_parse_expr`, `cp_oacc_check_attachments`, and `omp_mappable_type`.
- OpenMP reduction handling depends on earlier/out-of-chunk helpers including `finish_omp_reduction_clause`, `cp_omp_finish_iterators`, `cp_finish_omp_clause_doacross_sink`, and mapper/reduction support routines.
- Loop validation and lowering rely on C-family helpers outside this chunk: `dependent_omp_for_p`, `c_omp_check_loop_iv_exprs`, `c_omp_check_loop_iv`, and `c_finish_omp_for`.
- Constant evaluation, diagnostics, and type-trait semantics rely on many external helpers, including `cxx_eval_constant_expression`, `cxx_constant_value`, `find_failing_clause`, `diagnose_failing_condition`, `is_xible`, `is_nothrow_xible`, `is_trivially_xible`, `layout_compatible_type_p`, and `type_order_value`.
- The parser entry points that call these finishers are outside this chunk, especially OpenMP parser functions such as `cp_parser_omp_target`, static assertion parsing, decltype parsing, builtin parsing, and trait parsing.

