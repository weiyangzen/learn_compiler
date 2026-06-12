# Chunk Research: chunk_a20e618e49ba_0003

Source: `sources/gcc/gcc/cp/decl.cc`
Line range: 16160-21385

## Scope

This chunk begins in the final third of `grokdeclarator` and runs through the end of `decl.cc` before `gt-cp-decl.h` inclusion. It covers declaration construction for parameters, fields, functions, variables, friends, and static members; parameter/default-argument validation; special member and operator classification; tag lookup and base-class graph setup; enum creation/completion; function-definition setup/body/finalization; incomplete variable tracking; cleanup construction; static-member-function type conversion; COMDAT grouping; auto return deduction checks; and explicit-specifier normalization.

## APIs and Entry Points

- `require_complete_types_for_parms(tree parms)`: completes and relayouts parameter types for function definitions, updates `DECL_ARG_TYPE`, warns about ABI changes, and marks bad parameters as `error_mark_node`.
- `local_variable_p(const_tree t)` and `local_variable_p_walkfn(...)`: identify local variables, parameters, and `this` references for default-argument validation, skipping unevaluated contexts and type subtrees.
- `check_default_argument(tree decl, tree arg, tsubst_flags_t complain)`: validates default arguments, performs unevaluated implicit conversion to the parameter type, rewrites harmless null pointer constants to `nullptr_node`, and rejects local variable or `this` use.
- `type_is_deprecated(tree type)` / `type_is_unavailable(tree type)`: recursively inspect types, type names, pointer/reference/function/array/member-function-pointer wrappers, and overloaded variants for deprecated/unavailable markers.
- `grokparms(tree parmlist, tree *parms)`: converts parsed parameter declarations into a function parameter type list, emits diagnostics for invalid `void`, deprecated/unavailable/volatile parameter types, top-level cv stripping, invalid method-type parameters, unknown-bound arrays before C++17, and non-template default arguments.
- `copy_fn_p`, `move_fn_p`, `move_signature_fn_p`: classify copy and move constructors/assignment operators, including explicit-object member functions, optional trailing parameters, template/member-template exclusions, and pass-by-value invalid copy constructor detection.
- `grok_special_member_properties(tree decl)` and `grok_ctor_properties(...)`: update class flags for user/default/copy/list/constexpr constructors, copy assignment, and conversion operators; reject invalid copy-constructor shape `X(X)`.
- `grok_op_properties(tree decl, bool complain)`: validates overloaded operator declarations, records overloaded-operator code, handles allocation/deallocation operators, enforces member/non-member/static constraints, argument arity, no ellipsis/default arguments, conversion warnings, and Effective C++ warnings.
- `tag_name(enum tag_types code)`, `check_elaborated_type_specifier(...)`, `lookup_and_check_tag(...)`, `xref_tag(...)`: implement elaborated-type lookup, diagnostics, template handling, module redeclaration checks, and creation of forward class/union tags.
- `xref_basetypes(tree ref, tree base_list)`: builds direct/virtual base `binfo` hierarchy, checks base completeness and validity, applies base annotations, handles aggregate/POD flags, tracks diamond/repeated bases, and propagates inherited class flags.
- Enum APIs: `copy_type_enum`, `start_enum`, `enum_with_enumerator_for_linkage_p`, `finish_enum_value_list`, `finish_enum`, `build_enumerator`, `lookup_enumerator`, `cxx_simulate_enum_decl`.
- Simulated declarations: `cxx_simulate_record_decl` builds a synthetic record type from supplied fields.
- Function-definition APIs: `check_function_type`, `implicit_default_ctor_p`, `build_clobber_this`, `start_preparsed_function`, `start_function`, `use_eh_spec_block`, `do_push_parm_decls`, `store_parm_decls`, `maybe_prepare_return_this`, `maybe_return_this`, `begin_destructor_body`, `begin_function_body`, `finish_function_body`, `outer_curly_brace_block`, `finish_function`.
- Method and variable helpers: `grokmethod`, `maybe_register_incomplete_var`, `complete_vars`, `cxx_maybe_build_cleanup`.
- Type/linkage utilities: `static_fn_type`, `revert_static_member_fn`, `cp_tree_node_structure`, `cp_missing_noreturn_ok_p`, `cxx_comdat_group`, `fndecl_declared_return_type`, `undeduced_auto_decl`, `require_deduced_type`, `build_explicit_specifier`.

## Control Flow

The chunk starts inside `grokdeclarator`. It finalizes typedef-derived array/function handling, handles `TYPENAME` contexts, rejects abstract declarations in non-type contexts, validates `requires` placement, converts array/function parameter types to pointer types, turns eligible class-scope function types into member-function types, and constructs the final declaration according to context:

- `PARM`: builds `PARM_DECL`, records array-parameter decay, rejects bad specifiers and invalid placeholder parameters.
- `FIELD`: handles non-static data members, static data members, friend functions/classes, member functions, flexible array members, incomplete member types, invalid `concept`/`constexpr`/`constinit`/`consteval`, thread-local static members, class-scope constraints, and annotations on non-defining friends.
- Function declarations outside `FIELD`: validates storage/thread/constinit/virt-specifier misuse, rejects constructors/destructors in non-class scope, calls `grokfndecl`, handles explicit specifiers and invalid static linkage.
- Variables: calls `grokvardecl`, applies member context, constexpr/external restrictions, inline variable marking, decomposition declaration metadata, storage-class flags, variable constexpr/constinit flags, function result declaration setup, and `cp_apply_type_quals_to_decl`.

After `grokdeclarator`, the flow shifts to independent helpers:

1. Parameter lists are normalized by `grokparms`, with `check_default_argument` invoked for non-template default arguments.
2. Special members and operators are classified before class method checks and overload resolution use their flags.
3. Tag lookup and `xref_tag` provide forward references or existing type validation for class/union/enum names, including module-specific redeclaration handling.
4. `xref_basetypes` constructs inheritance metadata immediately after class tag creation and before class layout.
5. Enum processing is split into `start_enum`, repeated `build_enumerator` calls, `finish_enum_value_list`, and `finish_enum`.
6. Function definitions enter through `start_function` or `start_preparsed_function`, which set current function/class/template state, validate types, create result declarations, bind parameters, set linkage/interface/visibility, set up statement lists and contracts, and start lambda/function scopes.
7. Function bodies use `begin_function_body` / `finish_function_body` to bracket the actual compound statement and constructor/destructor prologue/epilogue semantics.
8. `finish_function` closes the statement tree, handles coroutines/contracts/EH specs, auto return deduction, missing return diagnostics, lambda constexpr marking, plugin callbacks, folding/genericization, NRV, unused warnings, no-throw inference, cleanup of current function state, and coroutine/contract outline emission.

## State and Data Mutations

- Declaration flags are heavily mutated: `DECL_EXTERNAL`, `DECL_THIS_EXTERN`, `DECL_THIS_STATIC`, `DECL_REGISTER`, `DECL_DECLARED_CONSTEXPR_P`, `DECL_DECLARED_CONSTINIT_P`, `DECL_STATIC_FUNCTION_P`, `DECL_NONCONVERTING_P`, `DECL_IN_AGGR_P`, `DECL_MODULE_EXPORT_P`, `DECL_RESULT`, `DECL_ARGUMENTS`, `DECL_INITIAL`, `DECL_SAVED_TREE`, `DECL_CONTEXT`, `TREE_PUBLIC`, `TREE_STATIC`, and operator new/delete markers.
- Class/type flags are set or propagated: `TYPE_HAS_USER_CONSTRUCTOR`, `TYPE_HAS_COPY_CTOR`, `TYPE_HAS_CONST_COPY_CTOR`, `TYPE_HAS_DEFAULT_CONSTRUCTOR`, `TYPE_HAS_LIST_CTOR`, `TYPE_HAS_CONSTEXPR_CTOR`, `TYPE_HAS_COPY_ASSIGN`, `TYPE_HAS_CONST_COPY_ASSIGN`, `TYPE_HAS_CONVERSION`, `TYPE_HAS_NEW_OPERATOR`, `TYPE_HAS_ARRAY_NEW_OPERATOR`, `TYPE_GETS_DELETE`, `CLASSTYPE_NON_AGGREGATE`, `CLASSTYPE_NON_LAYOUT_POD_P`, `CLASSTYPE_DIAMOND_SHAPED_P`, `CLASSTYPE_REPEATED_BASE_P`, `CLASSTYPE_VBASECLASSES`, `TYPE_BINFO`, `TYPE_VALUES`, enum min/max/precision/alignment/mode fields, `ENUM_UNDERLYING_TYPE`, `SCOPED_ENUM_P`, and opaque/fixed-underlying enum flags.
- Global/current parser state is changed: `current_function_decl`, `current_class_type`, `current_class_ptr`, `current_in_charge_parm`, `current_vtt_parm`, `current_binding_level`, `function_depth`, `cp_function_chain`, `current_eh_spec_block`, `input_location` in simulation, and vectors such as `incomplete_vars` and `keyed_classes`.
- Template and module state is consulted and sometimes adjusted through `processing_template_decl`, `push_template_decl`, `maybe_begin_member_template_processing`, `set_instantiating_module`, `set_originating_module`, `module_may_redeclare`, and module export/import flags.
- Cleanup generation may mark variables as used, attach scope cleanups, set `cp_function_chain->throwing_cleanup`, and clear expression locations on destructor/cleanup calls for debugger behavior.

## Dependencies

This chunk depends on earlier declaration parsing and semantic helpers, especially `grokdeclarator` setup variables and earlier definitions of `grokfndecl`, `grokvardecl`, `bad_specifiers`, `check_var_type`, `cp_build_parm_decl`, `build_memfn_type`, `apply_memfn_quals`, `set_virt_specifiers`, `store_explicit_specifier`, `check_explicit_specialization`, `mark_inline_variable`, `set_linkage_for_static_data_member`, and friend handling via `do_friend` / `make_friend_class`.

Class/type logic depends on class and name-lookup infrastructure: `lookup_name`, `lookup_elaborated_type`, `pushtag`, `make_class_type`, `redeclare_class_template`, `current_template_constraints`, `begin_class_definition`, `finish_struct`, `finish_member_declaration`, `copy_binfo`, `fixup_type_variants`, `complete_type_or_else`, `dependent_type_p`, and many `CLASSTYPE_*`/`TYPE_*` accessors.

Enum logic depends on constant evaluation and conversion helpers: `maybe_fold_non_dependent_expr`, `build_expr_type_conversion`, `perform_implicit_conversion`, `cxx_constant_value`, `int_fits_type_p`, `fold_convert`, `set_min_and_max_values_for_integral_type`, `rest_of_type_compilation`, and `clear_cv_and_fold_caches`.

Function lifecycle code depends on binding, template, RTL/function, statement, diagnostics, contracts, coroutine, OpenMP, Objective-C++, lambda, sanitizer, visibility, and genericization subsystems: `allocate_struct_function`, `begin_scope`, `store_parm_decls`, `start_function_contracts`, `maybe_apply_function_contracts`, `cp_coroutine_transform`, `cp_ubsan_maybe_initialize_vtbl_ptrs`, `initialize_vtbl_ptrs`, `push_base_cleanups`, `finish_eh_spec_block`, `cp_fold_function`, `cp_genericize`, `expand_or_defer_fn`, and plugin callbacks.

## Risks and Edge Cases

- The chunk starts mid-`grokdeclarator`; correct interpretation of local variables such as `decl_context`, `ctype`, `staticp`, `friendp`, `sfk`, `initialized`, `flags`, `declspecs`, `reqs`, and `type_quals` requires the previous chunk.
- Error recovery intentionally returns `error_mark_node`, null declarations, or dummy enum/class types in many branches. Downstream code must tolerate partially initialized declarations and types.
- Friend declarations have special handling for ignored standard attributes, annotations, module origin, defaulted in-class functions, and non-defining friend declarations. Mis-ordering attribute consumption would change warnings or attach attributes to the wrong entity.
- `grokparms` strips top-level qualifiers from function parameter types but preserves declaration types where needed. Consumers must distinguish function type list entries from `PARM_DECL` types.
- Explicit-object member functions alter copy/move detection because the object parameter is inspected before user parameters. This affects special member recognition and diagnostics.
- `grok_op_properties` has dialect-sensitive behavior for C++23 static `operator()`/`operator[]` and multidimensional `operator[]`; arity logic is intentionally different for member vs non-member operators.
- `xref_basetypes` uses `TYPE_MARKED_P` temporarily for duplicate/recursive-base detection and later for repeated-base detection. Early returns or new error paths must unmark types correctly.
- Enum completion intentionally separates the enum type's machine representation from diagnostic-only narrowed `ENUM_UNDERLYING_TYPE` precision. Changing this risks middle-end range assumptions.
- `finish_function` contains several ordering-sensitive steps: coroutine transform before EH/contracts finalization, statement-list pop before binding-level cleanup, constexpr body save before NRV, folding before genericization, and state reset before outlined coroutine/contract emission.
- `cxx_maybe_build_cleanup` combines GNU `cleanup` attributes with C++ destructor calls and constant-destruction handling. It also marks declarations used and records throwing cleanups, so it has semantic side effects beyond returning an expression.
- `revert_static_member_fn` removes the implicit object parameter and clears member-function qualifiers; callers must only use it after a member function is known to be static.

## Unresolved Cross-Chunk References

- The first lines are a continuation of `grokdeclarator`; the beginning of that function, its local variable initialization, and earlier declarator classification are outside this chunk.
- Many callees are defined earlier or in other files: `grokfndecl`, `grokvardecl`, `cp_finish_decl`, `finish_struct`, `pushdecl`, `duplicate_decls`, template substitution/deduction helpers, module ownership helpers, and contract/coroutine implementations.
- The parser call sites that decide when to invoke `start_enum`, `build_enumerator`, `finish_enum_value_list`, `start_function`, `begin_function_body`, `finish_function_body`, `finish_function`, and `grokmethod` are outside this chunk.
- ABI-sensitive behavior depends on target hooks (`targetm.cxx.cdtor_returns_this`, `targetm.warn_func_return`), target thunk/COMDAT macros, and command-line flags such as `flag_lifetime_dse`, `flag_coroutines`, `flag_strict_enums`, `flag_short_enums`, `flag_modules`, and sanitizer flags.
- The generated GC metadata include `gt-cp-decl.h` appears after the chunk and is not covered here.
