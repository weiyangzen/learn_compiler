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
