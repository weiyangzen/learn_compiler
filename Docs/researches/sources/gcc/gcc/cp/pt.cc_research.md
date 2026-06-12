# Research: sources/gcc/gcc/cp/pt.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_79ba17491bf0_0001: lines 1-8352
- chunk_ee79f6f8ae4d_0002: lines 8353-16576
- chunk_3a8f02203969_0003: lines 16577-25106
- chunk_071185b4c3ab_0004: lines 25107-33165
- chunk_caf7ba3ac3ab_0005: lines 33166-33932

## Synthesized Findings

### chunk_79ba17491bf0_0001 lines 1-8352

# Chunk Research: chunk_79ba17491bf0_0001

Source: `sources/gcc/gcc/cp/pt.cc` lines 1-8352

## Scope

This chunk is the opening part of GCC C++ front-end template handling. It establishes file-level template instantiation/specialization state, implements early template declaration and specialization processing, canonicalizes and constructs template parameters/argument packs, handles alias-template identity and dependency predicates, validates non-type template arguments, and begins template-template-parameter coercion/unification. The chunk ends mid-function in `unify_bound_ttp_args`, so the final deduction behavior for bound template-template parameters continues in the next chunk.

## APIs and Entry Points

- Access and current-function scope:
  - `push_access_scope`, `pop_access_scope`, and `current_function_decl_without_access_scope` temporarily move access checking into the scope of an instantiated function, variable, type, friend context, class member, or artificial deduction guide.
  - State touched: `saved_access_scope`, `current_function_decl`, nested-class/top-level scope stacks.

- Template declaration metadata:
  - `build_template_info`, `get_template_info`, and local `decl_template_info` create and retrieve `TEMPLATE_INFO` records from declarations, overload types, and bound template-template parameters.
  - `template_class_depth`, `instantiates_primary_template_p`, `primary_template_specialization_p`, `get_primary_template_innermost_parameters`, and `get_template_innermost_arguments` classify template nesting and primary specializations.

- Template header and scope lifecycle:
  - `begin_template_parm_list`, `end_template_parm_list`, overloaded `end_template_parm_list()`, `end_template_decl`, `begin_specialization`, `end_specialization`, `reset_specialization`, `begin_explicit_instantiation`, and `end_explicit_instantiation` maintain `processing_template_decl`, `processing_template_parmlist`, `processing_specialization`, `processing_explicit_instantiation`, `template_header_count`, and `current_template_parms`.
  - `maybe_begin_member_template_processing` / `maybe_end_member_template_processing` reconstruct template-parameter scopes for inline members, friend templates, and NSDMI handling via `inline_parm_levels`.

- Template argument vector manipulation:
  - `add_to_template_args`, `add_outermost_template_args`, `get_innermost_template_args`, `strip_innermost_template_args`, `template_parm_to_arg`, `template_parms_to_args`, `current_template_args`, and `template_args_variadic_p` build, slice, or recognize nested `TREE_VEC` template argument structures.
  - `expand_template_argument_pack`, `make_argument_pack`, and `copy_template_args` support packed argument representation and flattening.

- Specialization lookup and registration:
  - `retrieve_specialization`, `retrieve_local_specialization`, `register_specialization`, `reregister_specialization`, `register_local_specialization`, and `register_local_identity` manage global and local specialization maps.
  - `spec_hasher::{hash,equal}`, `hash_tmpl_and_args`, and `iterative_hash_template_arg` define hash/equality semantics for template specializations.
  - `is_specialization_of`, `is_specialization_of_friend`, `explicit_class_specialization_p`, and `finish_member_template_decl` identify and finalize specializations/friend relations.

- Explicit/partial specialization control:
  - `check_specialization_scope`, `check_specialization_namespace`, `check_explicit_instantiation_namespace`, `maybe_new_partial_specialization`, `maybe_process_partial_specialization`, `determine_specialization`, `check_explicit_specialization`, `process_partial_specialization`, and `check_unqualified_spec_or_inst` validate where and how explicit/partial specializations and explicit instantiations are declared.
  - `copy_default_args_to_explicit_spec` and helper copy default function arguments from primary templates to explicit function specializations.
  - `warn_spec_missing_attributes` diagnoses explicit specializations missing selected attributes from the primary.

- Template parameter construction and comparison:
  - `process_template_parm`, `build_template_parm_index`, `canonical_type_parameter`, `reduce_template_parm_level`, `template_parameter_pack_p`, `template_template_parameter_p`, `template_type_parameter_p`, `template_heads_equivalent_p`, `comp_template_parms`, `check_template_shadow`, and `redeclare_class_template` construct parameters, compare template heads, lower levels during substitution, and enforce redeclaration/default-argument rules.
  - `check_default_tmpl_args`, `fixed_parameter_pack_p`, and helpers enforce placement of defaults and packs.

- Pack expansion and pack discovery:
  - `uses_parameter_packs`, `find_parameter_packs_r`, `make_pack_expansion`, `make_pack_index`, `check_for_bare_parameter_packs`, `builtin_pack_fn_p`, `expand_builtin_pack_call`, and `expand_integer_pack` recognize written parameter packs, create `TYPE_PACK_EXPANSION` / `EXPR_PACK_EXPANSION` / `PACK_INDEX_*`, diagnose unexpanded packs, and implement built-in `__integer_pack`.

- Template declaration insertion:
  - `push_template_decl`, `push_template_decl_real`-adjacent helpers visible here, `add_inherited_template_parms`, and `num_template_headers_for_class` build or reuse `TEMPLATE_DECL`s, set `DECL_TEMPLATE_INFO` / `TYPE_TEMPLATE_INFO`, push namespace or friend declarations, handle member template specializations, and assign COMDAT behavior for implicit templates.

- Alias-template dependency and identity:
  - `variable_template_specialization_p`, `alias_type_or_template_p`, `alias_template_specialization_p`, `dependent_alias_template_spec_p`, `dependent_opaque_alias_p`, `complex_alias_template_p`, and `get_underlying_template` detect alias template specializations, decide when aliases are transparent/equivalent, and mark problematic dependent aliases structurally.

- Non-type template argument validation:
  - `convert_nontype_argument_function`, `check_valid_ptrmem_cst_expr`, `has_value_dependent_address`, `invalid_tparm_referent_p`, `create_template_parm_object`, `get_template_parm_object`, `tparm_object_argument`, and `convert_nontype_argument` implement strict `[temp.arg.nontype]` conversion and validation for integral, floating, pointer, reference, pointer-to-member, class NTTP, reflection, and `nullptr` arguments.

- Deduction diagnostics and template-template coercion:
  - `unify_*` diagnostic helpers return success/failure codes and optionally emit explanatory notes for deduction failure.
  - `coerce_template_template_parm`, `coerce_template_args_for_ttp`, `add_defaults_to_ttp`, `coerce_ttp_args_for_tta`, and the beginning of `unify_bound_ttp_args` compare template-template parameters, synthesize defaulted TTP variants for partial ordering, and start P0522R0-style argument adjustment.

## Control Flow

- Template headers are opened by `begin_template_parm_list`, which pushes a template-parameter scope, increments template-processing counters, records a header with `note_template_header`, and installs a dummy current parameter level. `process_template_parm` appends individual parameters into a list, `end_template_parm_list` replaces the dummy level with a concrete `TREE_VEC`, and `end_template_decl` later pops the scope and parameter chain.

- Declaration classification flows through `push_template_decl`. It determines whether the declaration is a primary template, partial specialization, member template, local template-like declaration, or friend. It first checks default arguments and bare packs, dispatches partial specializations to `process_partial_specialization`, then either builds a fresh `TEMPLATE_DECL`, reuses an existing one, validates out-of-class template headers, or records uninstantiated template friends. Finally it installs `DECL_TEMPLATE_INFO` or `TYPE_TEMPLATE_INFO` and marks dependent alias types specially.

- Explicit specialization flow starts in `check_explicit_specialization`. It uses `current_tmpl_spec_kind`, `template_header_count`, `processing_specialization`, and declaration shape to distinguish ordinary declarations, explicit instantiations, explicit specializations, member specializations, and partial variable specializations. It normalizes non-`TEMPLATE_ID_EXPR` declarators with lookup, calls `determine_specialization` to find the unique target template/member function, sets `DECL_TEMPLATE_INFO`, copies defaults/constraints/linkage/protection, registers full specializations when not still processing a template, or delegates explicit instantiation to `instantiate_template`.

- Partial specialization flow begins in `maybe_process_partial_specialization` for type declarations and in `check_explicit_specialization`/`push_template_decl` for variable templates. `maybe_new_partial_specialization` may allocate a distinct class type and implicit typedef when constraints distinguish a new constrained partial specialization. `process_partial_specialization` then ensures specialization parameters are deducible, argument counts and pack placement are valid, non-type argument parameter-type dependencies are legal, creates a partial `TEMPLATE_DECL`, links it from `DECL_TEMPLATE_SPECIALIZATIONS`, records `TI_PARTIAL_INFO`, sets module ownership, and rechecks prior instantiations for ambiguity or specialization-after-instantiation diagnostics.

- Specialization table operations hash by template identity plus structurally significant template arguments. `retrieve_specialization` chooses `type_specializations` for class templates and `decl_specializations` otherwise. `register_specialization` is decl-oriented and handles duplicate declarations, late explicit specialization after an unused implicit instantiation, namespace correction, clone metadata updates, and instantiation-list bookkeeping for forward template functions, CMIs, and variable templates. Class partial specialization registration is maintained separately through `DECL_TEMPLATE_SPECIALIZATIONS`.

- Pack discovery walks syntax with `cp_walk_tree`, intentionally not through ordinary typedefs except alias template arguments. `make_pack_expansion` constructs the proper expansion node after collecting packs, with a special base-initializer `TREE_LIST` path. `check_for_bare_parameter_packs` uses the same walker to diagnose unexpanded packs only at full-expression/type boundaries, with special handling for lambdas and capture packs.

- Non-type argument conversion first resolves non-dependent syntactic forms under a `processing_template_decl_sentinel`, tracks value dependence, optionally performs constant-expression conversion, then switches by parameter kind. Pointers/references validate referents and linkage/storage, function pointers select overloads via `instantiate_type`, pointer-to-member arguments require valid `PTRMEM_CST` forms, class-type NTTPs become template parameter objects, and reflection arguments must be `REFLECT_EXPR`s or dependent.

- Template-template parameter comparison begins by comparing corresponding parameter kinds and packs, substituting outer arguments into dependent non-type parameter types where needed. For bound TTPs, this chunk starts `unify_bound_ttp_args`: it flattens packs, conditionally adjusts parameter arguments under `flag_new_ttp` for P0522R0, and calls `unify`. The rest of this branch is outside the requested line range.

## State and Data Structures

- Deferred instantiation state: `pending_templates`, `last_pending_template`, and `current_tinst_level` are declared here but their allocation/processing is later in the file.
- Template parsing state: `processing_template_parmlist`, `template_header_count`, `inline_parm_levels`, `current_template_parms`, and external globals such as `processing_template_decl`, `processing_specialization`, and `processing_explicit_instantiation`.
- Access state: `saved_access_scope` stores temporary `current_function_decl` overrides created by `push_access_scope`.
- Specialization state: `decl_specializations` and `type_specializations` are `hash_table<spec_hasher>` maps keyed by `spec_entry`; `local_specializations` is managed by `local_specialization_stack`.
- Comparison flags: `comparing_specializations`, `comparing_dependent_aliases`, and `comparing_for_partial_ordering` alter structural type/template argument comparison behavior during hashing and partial ordering.
- Canonical parameter caches: `canonical_template_parms` is declared for canonical template parms, while `ctp_table` canonicalizes template type parameters by structural hash/equality.
- Alias caches: `complex_alias_tmpl_info` caches `complex_alias_template_p` results, either booleans or a `TREE_VEC` of used parameters.
- NTTP object state: `tparm_obj_values` maps synthesized template parameter objects to original non-zero initializers that contain pointer-to-member-sensitive values.
- TTP defaulting cache: `defaulted_ttp_cache` maps original template-template parameters to cloned variants with match-all defaults.

## Dependencies

- Core GCC tree APIs and macros from `cp-tree.h` dominate: `TREE_CODE`, `DECL_*`, `TYPE_*`, `CLASSTYPE_*`, `TI_*`, `TMPL_ARGS_*`, `TMPL_PARMS_*`, `TREE_VEC_*`, and `PACK_EXPANSION_*`.
- Name lookup and scope dependencies include `current_scope`, `current_namespace`, `pushdecl`, `pushdecl_namespace_level`, `pushdecl_top_level_and_finish`, `begin_scope`, `finish_scope`, `poplevel`, `push_nested_class`, `pop_nested_class`, `push_to_top_level`, and `pop_from_top_level`.
- Constraint/concepts dependencies include `get_constraints`, `set_constraints`, `current_template_constraints`, `equivalent_constraints`, `strictly_subsumes`, `more_constrained`, `constraints_satisfied_p`, `template_requirements_equivalent_p`, and `finish_shorthand_constraint`.
- Template substitution/deduction dependencies include `tsubst`, `tsubst_expr`, `tsubst_function_type`, `tsubst_template_parms`, `get_bindings`, `most_specialized_instantiation`, `most_specialized_partial_spec`, `coerce_template_parms`, `instantiate_template`, `instantiate_type`, and `unify`.
- Diagnostics use `error`, `error_at`, `permerror`, `pedwarn`, `warning_at`, `inform`, `inform_n`, `sorry`, `auto_diagnostic_group`, and `auto_diagnostic_nesting_level`.
- Constant evaluation/conversion dependencies include `build_converted_constant_expr`, `maybe_constant_value`, `cxx_constant_value`, `require_*constant_expression`, `perform_qualification_conversions`, `decay_conversion`, `fold_convert`, and `convert_from_reference`.
- Modules/ABI/codegen-adjacent dependencies appear through `set_instantiating_module`, `set_defining_module_for_partial_spec`, `module_maybe_has_cmi_p`, `mangle_template_parm_object`, `comdat_linkage`, and assembler-name setup for NTTP objects.

## Risks and Edge Cases

- Many APIs mutate global frontend state and assume balanced enter/exit calls. Imbalanced `push_access_scope`/`pop_access_scope`, `maybe_begin_member_template_processing`/`maybe_end_member_template_processing`, or template header begin/end calls can corrupt current function, scope, or template depth.
- `add_outermost_template_args` temporarily mutates `TREE_VEC_LENGTH(args)` to splice levels. Any unexpected reentrancy or observation of `args` during that window would see an inconsistent argument depth.
- Specialization hashing depends on comparison globals and careful stripping/canonicalization. Mismatches between `iterative_hash_template_arg` and `template_args_equal`/`comp_template_args` can produce missed or colliding specializations.
- `register_specialization` rewrites existing implicit instantiations in place when a late explicit specialization is still legal. This preserves pointers but is sensitive to clone metadata, namespace checks, and `DECL_INITIAL` state.
- Partial specialization handling is constraint-aware and can create separate type nodes sharing the same canonical type. Consumers must not assume canonical type identity implies the same constrained partial definition.
- Pack discovery intentionally avoids walking into some nodes, typedefs, and pack expansion patterns. New tree codes with hidden template parms or extra-args behavior must be added here or pack diagnostics/substitution can become unsound.
- `expand_integer_pack` bounds the generated vector by an `int`-sized allocation calculation, but still may create very large vectors before other resource limits intervene.
- Non-type argument conversion is intentionally stricter than ordinary conversion and contains double-coercion compatibility paths. Refactoring risks changing diagnostics, overload resolution, or acceptance of previously generated internal trees.
- C++20 class NTTP objects store original values for non-zero initializers in `tparm_obj_values` to survive later initializer lowering. Missing entries or using `DECL_INITIAL` unconditionally can lose pointer-to-member identity.
- `coerce_ttp_args_for_tta` increments/decrements `processing_template_decl` manually rather than via a sentinel; early returns or new error paths must preserve balance.

## Unresolved Cross-Chunk References

- `pending_template` allocation, `add_pending_template`, `reopen_tinst_level`, template instantiation queue processing, and `current_tinst_level` behavior are declared or referenced here but implemented later.
- Substitution-heavy functions declared up front but not defined in this chunk include `tsubst_decl`, `tsubst_stmt`, `tsubst_scope`, `tsubst_name`, `instantiate_alias_template`, `tsubst_attributes`, and `instantiate_body`.
- Deduction and unification are only partially covered. `unify`, `unify_pack_expansion`, `resolve_overloaded_unification`, `try_one_overload`, `type_unification_real`, `get_template_base`, and most of `unify_bound_ttp_args` continue outside this range.
- Template argument coercion is incomplete in this chunk: `convert_template_argument`, `coerce_template_parms`, and the caller paths that use `convert_nontype_argument` are later.
- Partial ordering helpers such as `more_specialized_fn`, `most_specialized_partial_spec`, and the full `get_partial_spec_bindings` behavior are referenced but outside this chunk.
- Local specialization stack relies on external `local_specializations` storage and later substitution paths to populate and consume it.
- `canonical_template_parms` is declared in this chunk but not substantively used in the visible range.
- The file boundary cuts off line 8352 inside `unify_bound_ttp_args` after `if (flag_new_ttp`, so the success/fallback behavior for adjusted bound TTP argument deduction must be read in the next chunk before drawing conclusions about TTP unification.


### chunk_ee79f6f8ae4d_0002 lines 8353-16576

# Chunk Research: chunk_ee79f6f8ae4d_0002

Source path: `sources/gcc/gcc/cp/pt.cc`  
Line range: 8353-16576

## Scope Notes

This chunk starts inside the tail of template argument unification logic and ends inside `tsubst_arg_types`, so both boundaries have live cross-chunk dependencies. The covered code is a major part of GCC C++ template processing: template-template-parameter compatibility, template argument coercion, argument equality, instantiation context tracking, class template instantiation, pack expansion substitution, fold expression expansion, template parameter and default argument substitution, lambda regeneration helpers, and the opening cases of declaration substitution.

## APIs and Responsibilities

- `coerce_template_template_parms` checks whether a template template argument can bind to a template template parameter. It implements both legacy arity/kind checks and the newer P0522R0 partial-ordering-style matching when `flag_new_ttp` is enabled. It compares innermost parameter lists, handles variadic template template parameters, maps outer template arguments for nested template template parameters, and delegates individual parameter compatibility to `coerce_template_template_parm`.
- `template_template_parm_bindings_ok_p` validates already-deduced template template parameter bindings after deduction. It unwraps argument packs and pack expansions, normalizes `TEMPLATE_TEMPLATE_PARM` arguments to their template decls, and reuses `coerce_template_template_parms` for DR150 conformance.
- `canonicalize_type_argument` and `canonicalize_expr_argument` strip typedefs and attributes from type and expression template arguments, warning under `tf_warning` when attributes are ignored.
- `is_compatible_template_arg` enforces C++20 constraint compatibility for template template arguments by substituting the parameter constraints into the argument's parameter context and checking `ttp_subsumes`.
- `maybe_convert_nontype_argument` and `dependent_implicit_conv_p` preserve dependent non-type-template-argument conversions with `IMPLICIT_CONV_EXPR` nodes when conversion cannot be completed yet, especially for aliases and concepts that substitute arguments directly into dependent types.
- `convert_template_argument` is the central coercion API for one template argument. It distinguishes type, non-type, and template-template parameters; handles injected-class-names, missing `typename`, argument packs, alias/concept forced conversions, non-type auto deduction, array/function decay, constraint mismatch diagnostics, built-in function rejection, and canonicalization.
- `coerce_template_parameter_pack`, `pack_expansion_args_count`, and `coerce_template_parms` convert an argument vector against a template parameter list. They handle ordinary parameters, defaults, variadic packs, fixed parameter packs, pack expansion arguments, alias/concept DR1430 restrictions, partial substitution cases, default argument counts, and full multi-level argument return when the input parameter list has multiple levels.
- `template_args_equal`, `comp_template_args`, and `comp_template_args_porder` compare template arguments. They know about `any_targ_node`, C++20 class NTTP const wrappers, alias-template dependency rules, pack expansions, argument packs, type identity, and non-type conversion wrappers.
- `freelist<T>` plus specializations for `tree_node` implement small GC-backed free lists used by template instantiation bookkeeping. The chunk defines free lists for `TREE_LIST`, `tinst_level`, and `pending_template`.
- `tinst_level::to_list`, `inc_refcount_use`, `tinst_level::free`, `dec_refcount_use`, and `set_refcount_ptr` manage reference-counted instantiation-stack nodes, including conversion of split instantiation levels into `TREE_LIST` form and safe reuse through free lists.
- `add_pending_template` queues a declaration or type for later template instantiation, preserving the current instantiation context with refcounted `tinst_level` objects and marking `TI_PENDING_TEMPLATE_FLAG`.
- `lookup_template_function` builds a `TEMPLATE_ID_EXPR` for overloaded functions, identifiers, or baselinks.
- `maybe_get_template_decl_from_type_decl` maps injected-class-name `TYPE_DECL`s, including ambiguous lists of injected-class-names, back to their class template decl when that is the intended template-id target.
- `adjust_type_for_entering_scope` and `tsubst_entering_scope` normalize a dependent implicit instantiation back to the primary template type when entering scope.
- `lookup_template_class` resolves and forms class or enum template specializations. It looks up the template from identifiers, type decls, class types, enum types, type templates, and template template parameters; handles alias templates; fills missing outer member-template arguments; coerces arguments; checks constraints and instantiated arguments; reuses existing `type_specializations`; builds new class or enum types; registers specializations; handles partial instantiation of member templates; propagates visibility, module export state, ABI tags, and template info.
- `lookup_template_variable`, `finish_template_variable`, and `lookup_and_finish_template_variable` build and optionally instantiate variable template-id expressions once dependencies and constraints allow.
- `corresponding_template_parameter_list`, `corresponding_template_parameter`, `for_each_template_parm`, `find_template_parameter_info`, `find_template_parameters`, `uses_template_parms`, `uses_template_parms_level`, `uses_outer_template_parms`, and `uses_outer_template_parms_in_constraints` form a template-parameter discovery and dependency-classification subsystem. They traverse types, expressions, constraints, aliases, lambdas, default arguments, and non-deduced contexts according to caller policy.
- `push_tinst_level_loc`, `push_tinst_level`, `pop_tinst_level`, `tinst_complete_p`, `reopen_tinst_level`, and `outermost_tinst_level` maintain the template instantiation stack, diagnostics context, recursion depth, dump output, module purview flags, and error propagation.
- `non_templated_friend_p`, `tsubst_friend_function`, and `tsubst_friend_class` instantiate friend declarations found in templates. They handle explicit friend specializations, namespace injection, hidden imports, member friends, redeclaration matching, module attachment, constraint substitution, and reassociation of existing specializations when an in-class friend definition becomes the more general template.
- `can_complete_type_without_circularity` guards class member instantiation against circular completion.
- `tsubst_contract`, `tsubst_contract_specifier`, and `tsubst_contract_specifiers` instantiate dependent contract specifiers, including result variables for postconditions and `this` injection for member functions.
- `tsubst_attribute`, `tsubst_attributes`, and `apply_late_template_attributes` substitute delayed dependent attributes. Special cases include OpenMP `declare simd`, `declare variant`, GNU attributes that take identifiers, attribute pack expansions, type attributes, and suppression of context-sensitive implicit attributes during late application.
- `perform_instantiation_time_access_checks` replays deferred access checks in the instantiated template context. `maybe_diagnose_erroneous_template` reports parse-time template errors when the template is actually instantiated.
- `instantiate_class_template` completes a class or enum template specialization. It chooses the primary or most specialized partial specialization, sets instantiation context and top-level/function context, substitutes bases, attributes, member declarations, friend classes/functions, fields, static data members, nested tags, and member functions, performs access checks, completes layout, marks used members, records erroneous instantiations, handles lambda scope, and updates keyed class state.
- `tsubst_template_arg`, `extract_fnparm_pack`, `make_fnparm_pack`, `argument_pack_element_is_expansion_p`, `make_argument_pack_select`, `use_pack_expansion_extra_args_p`, and `gen_elem_of_pack_expansion_instantiation` provide lower-level utilities for pack expansion and argument substitution.
- `expand_empty_fold`, `fold_expression`, `tsubst_fold_expr_pack`, `tsubst_fold_expr_init`, `expand_left_fold`, `tsubst_unary_left_fold`, `tsubst_binary_left_fold`, `expand_right_fold`, `tsubst_unary_right_fold`, and `tsubst_binary_right_fold` implement C++17 fold-expression substitution and expansion, including empty-pack identities and operator rebuilding.
- `el_data`, `extract_locals_r`, `extract_local_specs`, `build_extra_args`, and `add_extra_args` preserve local specializations and template argument state across partial pack-expansion substitution, including lambdas, local typedefs, decomposition declarations, and unevaluated operands.
- `reconstruct_lambda_capture_pack` rebuilds lambda capture proxy packs for constraints and unevaluated contexts where the usual lambda instantiation path has not populated `local_specializations`.
- `tsubst_pack_expansion` is the central pack-expansion substitution engine. It maps parameter packs to argument packs, supports base-pack and builtin-pack expansion, handles function parameter packs, capture packs, field packs, structured binding packs, partial substitutions with `PACK_EXPANSION_EXTRA_ARGS`, local specialization isolation, element-by-element expansion, and restoration of argument-pack mappings.
- `tsubst_tree_vec`, `tsubst_pack_index`, `make_argument_pack`, `copy_template_args`, `tsubst_argument_pack`, and `tsubst_template_args` substitute template-argument containers, pack indexes, argument packs, and nested multi-level argument vectors.
- `tsubst_template_parms_level`, `tsubst_template_parms`, `tsubst_template_parm`, and `tsubst_each_template_parm_constraints` substitute template parameter declarations, defaults, and constraints.
- `defarg_insts_for`, `tsubst_default_argument`, and `tsubst_default_arguments` cache and instantiate function default arguments in the proper template and access-checking context.
- `store_explicit_specifier` and `lookup_explicit_specifier` maintain a cache from declarations to dependent `explicit(...)` specifiers.
- `rebuild_function_or_method_type` and `maybe_rebuild_function_decl_type` rebuild function or method types after substitution when parameter declaration types and function type argument lists disagree.
- `tsubst_function_decl` creates or retrieves function template instantiations and partial instantiations. It handles local decls, lambda call operators, friend special cases, specialization lookup/registration, type and parameter substitution, explicit object lambda checks, constraints, contracts, attributes, constructors/destructors, default arguments, OpenMP reductions/variants, visibility, and section names.
- `tsubst_template_decl` creates substituted template declarations for member templates, class templates, function templates, and template template parameters, wiring substituted results back to the new `TEMPLATE_DECL` and optionally registering partial instantiations.
- `lambda_fn_in_template_p`, `regenerated_lambda_fn_p`, `most_general_lambda`, `lambda_regenerating_args`, and `enclosing_instantiation_of` support lambda regeneration and mapping between original template lambda functions and instantiated enclosing functions.
- `tsubst_decl` begins a large declaration-substitution dispatcher. In this chunk it covers `TEMPLATE_DECL`, `FUNCTION_DECL`, `PARM_DECL`, `FIELD_DECL`, `USING_DECL`, `TYPE_DECL`, `VAR_DECL`, and `NAMESPACE_DECL`. It copies declarations, substitutes types, expands parameter and field packs, handles local specializations, static/local variable contexts, typedef preservation, value expressions, OpenMP mapper naming, late attributes, specialization table registration, and source-location restoration.
- `tsubst_function_parms` and the start of `tsubst_arg_types` substitute function parameter type chains, including pack-expanded parameter types and special default-argument behavior for lambdas and local decls. The body continues past this chunk.

## Control Flow

The early chunk is organized around argument normalization. `coerce_template_parms` first classifies parameter-list shape, expands or preserves argument packs depending on whether ordinary parameters follow packs, rejects impossible argument counts, then iterates parameter and argument positions. Ordinary arguments go through `convert_template_argument`; pack parameters go through `coerce_template_parameter_pack`; defaults are substituted with `tsubst_template_arg`; partially known packs can cause the function to return stripped, still-dependent arguments instead of a fully coerced vector. This flow is heavily controlled by `complain`, `require_all_args`, `tf_partial`, and template/pack shape.

Template-id lookup then branches by syntactic input. `lookup_template_class` resolves the template decl, strips some alias cases for pack handling, dispatches template-template-parameter binding directly, instantiates alias templates immediately, checks for current-class shortcuts and existing specializations, validates constraints and concrete arguments, substitutes enclosing contexts, builds the class or enum node, registers it in `type_specializations`, and records it on `DECL_TEMPLATE_INSTANTIATIONS`. The path is intentionally lookup-first to avoid repeated constraint checking and recursive duplicate type construction.

Instantiation context is stack-based. `push_tinst_level_loc` refuses excessive depth, avoids additional non-constant instantiations after errors, allocates a `tinst_level`, links it to `current_tinst_level`, emits optional dumps, and increments `tinst_depth`. `pop_tinst_level` restores `input_location`, marks whether errors occurred in the level, drops the refcounted current level, and decrements depth. Deferred instantiations use `reopen_tinst_level` to rebuild the stack from a saved level.

`instantiate_class_template` is a long staged pipeline. It marks the target type as being defined, chooses primary or partial-specialization pattern/arguments, pushes instantiation and top-level or function context, substitutes bases under deferred access checking, applies late type attributes, enters the class scope, then walks `CLASSTYPE_DECL_LIST`. The member loop treats nested types, member functions, fields/static data, static assertions, friend classes, friend functions, lambda artifacts, pack-expanded captures, and OpenMP reductions separately. After member processing it finishes layout, records errors, replays access checks, marks `attribute used` members, unwinds scope/state, and queues keyed classes.

Pack expansion flow is centralized in `tsubst_pack_expansion`. It first merges saved extra arguments from earlier partial substitutions, then scans each parameter pack used by the expansion to find the matching argument pack. Depending on pack kind, it may retrieve local specializations, synthesize dummy function parameter packs, reconstruct lambda capture packs, expand structured binding packs, or use template argument levels. If all packs are available and lengths match, it may optimize simple `T...` expansions or expand each element by temporarily replacing pack arguments with `ARGUMENT_PACK_SELECT`. If packs are unavailable or incompatible, it returns a new dependent pack expansion with saved extra args.

Declaration substitution dispatch starts in `tsubst_decl`. The covered cases copy or reuse declarations depending on specialization-table hits, local-specialization hits, and dependency. Function and template declarations delegate to `tsubst_function_decl` and `tsubst_template_decl`. Parameter and field declarations can return chains or `TREE_VEC`s when pack expansions produce multiple concrete declarations. Variable/type declarations manage local vs namespace/class scope, instantiate types and value expressions, register specializations, clear initialization/layout state, and defer initializers.

## State and Data Structures

- Global and file-static instantiation state in this chunk includes `tinst_depth`, `depth_reached`, `tinst_dump_id`, `last_error_tinst_level`, `current_tinst_level` (declared elsewhere), `pending_templates`, `last_pending_template`, `tree_list_freelist_head`, `tinst_level_freelist_head`, and `pending_template_freelist_head`.
- Specialization caches are mutated through `type_specializations`, `decl_specializations`, `register_specialization`, `retrieve_specialization`, and direct `spec_entry` insertion/removal. These tables are critical for canonicalizing template specializations and avoiding recursive duplicate instantiation.
- Template argument vectors use `TREE_VEC`, nested multi-level vectors, `NON_DEFAULT_TEMPLATE_ARGS_COUNT`, `ARGUMENT_PACK_ARGS`, `TYPE_ARGUMENT_PACK`, `NONTYPE_ARGUMENT_PACK`, and `ARGUMENT_PACK_SELECT`.
- Pack expansions use `PACK_EXPANSION_PATTERN`, `PACK_EXPANSION_PARAMETER_PACKS`, `PACK_EXPANSION_EXTRA_ARGS`, `PACK_EXPANSION_LOCAL_P`, `PACK_EXPANSION_SIZEOF_P`, `PACK_EXPANSION_AUTO_P`, and `PACK_EXPANSION_FORCE_EXTRA_ARGS_P`.
- Constraint state is read and rewritten through `get_constraints`, `set_constraints`, `TEMPLATE_PARMS_CONSTRAINTS`, `TEMPLATE_PARM_CONSTRAINTS`, `tsubst_constraint_info`, `tsubst_constraint`, and `ttp_subsumes`.
- `local_specializations` and `local_specialization_stack` are used extensively for local decl substitution, pack element selection, lambda captures, structured bindings, and delayed pack-expansion extra args.
- Module and visibility state is propagated with `set_instantiating_module`, `DECL_MODULE_EXPORT_P`, `DECL_MODULE_PURVIEW_P`, `module_kind`, `propagate_defining_module`, `module_may_redeclare`, `determine_visibility`, and import/hidden-friend lookup.
- Diagnostic and semantic-context state includes `processing_template_decl`, `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `input_location`, `current_class_ptr`, `current_class_ref`, access-check deferral stacks, lambda scopes, namespace/class push/pop state, `maximum_field_alignment`, `at_eof`, `errorcount`, and `sorrycount`.
- Caches introduced here include `defarg_inst`, which maps a function decl to cached default argument instantiations, and `explicit_specifier_map`, which maps declarations to dependent explicit specifiers.

## Dependencies

This chunk depends on GCC C++ front-end tree infrastructure and many APIs defined elsewhere in `pt.cc` and neighboring C++ front-end files:

- Tree classification and access macros such as `TREE_CODE`, `TREE_TYPE`, `TREE_VALUE`, `TREE_PURPOSE`, `TYPE_P`, `DECL_P`, `CLASS_TYPE_P`, `PACK_EXPANSION_P`, `ARGUMENT_PACK_P`, `TMPL_ARGS_DEPTH`, and many class/function/template-specific flags.
- Template substitution, lookup, and deduction helpers including `tsubst`, `tsubst_expr`, `tsubst_scope`, `tsubst_name`, `unify`, `unify_pack_expansion`, `coerce_template_template_parm`, `coerce_template_args_for_ttp`, `bind_template_template_parm`, `most_general_template`, `most_specialized_partial_spec`, `instantiate_alias_template`, `instantiate_template`, and `instantiate_decl`.
- Constraint and concepts support including `constraints_satisfied_p`, `diagnose_constraints`, `maybe_substitute_reqs_for`, `concept_definition_p`, and associated constraint tree structures.
- Class construction and semantic APIs such as `make_class_type`, `start_enum`, `tsubst_enum`, `xref_basetypes`, `push_nested_class`, `finish_member_declaration`, `finish_struct_1`, `make_friend_class`, `add_friend`, `check_classfn`, `complete_type`, and layout/visibility helpers.
- Function and expression building APIs including overload/operator builders, default argument checking, lambda helpers, OpenMP clause conversion, contract processing, attribute application, and access checking.
- GC and diagnostics infrastructure: `ggc_alloc`, `GTY`, `hash_table`, `auto_timevar`, `auto_diagnostic_group`, `warning_sentinel`, Valgrind annotations, pretty printers, and source-location sentinels.

## Risks and Edge Cases

- Pack handling has many partial-substitution escape paths. Returning `NULL_TREE`, a new `PACK_EXPANSION_*`, a `TREE_VEC`, or `error_mark_node` are all meaningful outcomes depending on context. Callers must preserve these distinctions or can mis-handle dependent packs, alias templates, concepts, and lambda captures.
- Several routines temporarily mutate argument vectors or tree-vector lengths, notably fixed parameter pack coercion and `gen_elem_of_pack_expansion_instantiation`. Failure to restore these mutations would corrupt later substitution.
- `coerce_template_parms` uses argument-count heuristics before fixed parameter packs are fully known and later jumps back to `bad_nargs` after recomputing counts. Error paths here are sensitive to `complain` flags and can silently defer diagnostics.
- Template-template-parameter matching has dual semantics controlled by `flag_new_ttp`; changes to old arity matching can conflict with P0522R0 behavior or constraint compatibility.
- `convert_template_argument` mixes user diagnostics, canonicalization, constraint checking, auto deduction, and dependent conversion representation. Small changes can affect overload resolution, partial ordering, mangling identity, and attribute warnings.
- Specialization-table operations are recursion-sensitive. `lookup_template_class`, `tsubst_function_decl`, `tsubst_template_decl`, and `tsubst_decl` all perform lookup before or during construction and sometimes recheck after substitution because substitution can recursively create the same specialization.
- Friend instantiation rewrites existing declarations and can reassociate already-registered specializations with a different more-general template. This is high risk for modules, hidden friends, namespace injection, and ODR identity.
- `instantiate_class_template` intentionally does not instantiate default arguments or static data member initializers in many cases. Eager substitution here would violate [temp.inst] and can trigger unwanted diagnostics or side effects.
- `perform_instantiation_time_access_checks` substitutes type scopes in deferred checks. Incorrect scope substitution can make diagnostics point to wrong locations or allow/reject private/protected access incorrectly.
- Lambda-related pack and local-specialization code relies on source-location and closure-field naming assumptions. `reconstruct_lambda_capture_pack` explicitly describes its approach as a workaround and is fragile around regenerated lambdas and constraints.
- Late attribute substitution has OpenMP-specific deep tree rewrites and validation of constant integer/string properties. Attribute pack expansion can return a chain rather than a single attribute node, so list-splicing callers are easy to break.
- The `freelist<tree_node>` specialization depends on `TREE_LIST` layout and duplicates part of `build_tree_list` initialization behavior; comments note it can go out of sync.
- `limit_bad_template_recursion` suppresses further instantiations after errors for neglectable declarations. This reduces cascades but risks hiding follow-on diagnostics if classification is wrong.
- `tsubst_decl` begins a large dispatcher whose later cases and cleanup are outside this chunk. The visible cases restore `input_location` through a local `out` label; additions must preserve that exit discipline.

## Unresolved Cross-Chunk References

- The chunk starts at line 8353 inside an enclosing unification function. The function name, setup of `parmvec`/`argvec`, and earlier non-deduced-context handling are in the previous chunk.
- `coerce_template_template_parm`, `unify`, `unify_pack_expansion`, `unify_success`, and `unify_too_few_arguments` are used at the start but defined outside this chunk.
- `current_tinst_level`, `pending_templates`, `last_pending_template`, `tinst_level` and `pending_template` struct definitions, and several methods like `split_list_p`, `tree_list_p`, `get_node`, and `maybe_get_node` are declared outside this line range.
- Many central substitution helpers (`tsubst`, `tsubst_expr`, `tsubst_scope`, `tsubst_name`, `tsubst_stmt`) are called throughout; their definitions are outside or later than this chunk.
- `instantiate_class_template` is complete in this chunk, but it calls class layout, friend, OpenMP, lambda, access-checking, module, and visibility subsystems defined elsewhere.
- `tsubst_decl` is not complete in this chunk in the broader source file; this range includes its cases through `NAMESPACE_DECL`, but downstream callers and additional substitution functions continue after line 16576.
- `tsubst_arg_types` is cut off at line 16576 in the middle of handling `DEFERRED_PARSE` default arguments after type decay and recursive tail substitution. The remaining logic for rebuilding the argument type chain is in the next chunk.
- Fold-expression substitution helpers are present, but the dispatcher that invokes them for `FOLD_EXPR` nodes is outside this chunk.
- Contract support in this chunk depends on contract tree predicates/builders and `flag_contracts` behavior defined outside the range.
- OpenMP attribute and declaration support depends on OpenMP clause conversion/finalization helpers declared elsewhere; only the template substitution paths are visible here.


### chunk_3a8f02203969_0003 lines 16577-25106

# Chunk Research: chunk_3a8f02203969_0003

Source: `sources/gcc/gcc/cp/pt.cc`
Line range: 16577-25106

## Scope

This chunk is the central template-substitution and deduction section of the C++ front end.  It starts in function-type substitution, runs through the generic `tsubst` dispatcher for types/templates/declarations, qualified-id and member lookup substitution, OpenMP/OpenACC clause and statement substitution, lambda instantiation, expression substitution, template specialization instantiation, and the front half of function-template argument deduction.

The range begins after `tsubst_arg_types` has already been defined and ends inside `type_unification_real`; the final default-argument substitution and retry logic of that function is cross-chunk continuation.

## APIs And Entry Points

Public or externally visible functions defined in this chunk:

- `tsubst_tree_list(tree, tree, tsubst_flags_t, tree)`: substitutes through `TREE_LIST` purpose/value/chain fields, expanding packs in purpose/value positions.
- `tsubst(tree, tree, tsubst_flags_t, tree)`: main type/declaration/template argument substitution dispatcher for non-expression trees.
- `tsubst_lambda_expr(tree, tree, tsubst_flags_t, tree)`: builds an instantiated lambda expression, closure type, captures, call operator, body, and conversion operator.
- `tsubst_expr(tree, tree, tsubst_flags_t, tree)`: main expression substitution dispatcher with semantic rebuilding.
- `instantiate_template(tree, tree, tsubst_flags_t)`: instantiates function, variable, alias, and clone templates for a template-argument vector.
- `fn_type_unification(...)`: performs function-template argument deduction and returns a matching specialization.

Static helpers defined here:

- Function/type substitution: `tsubst_function_type`, `tsubst_exception_specification`, `tsubst_splice_scope`, `tsubst_splice_expr`, `in_expansion_stmt_p`, `tsubst_scope`, `tsubst_name`.
- Lookup/member helpers: `filter_memfn_lookup`, `tsubst_baselink`, `tsubst_qualified_id`, `tsubst_init`, `maybe_dependent_member_ref`.
- OpenMP/OpenACC helpers: `tsubst_omp_clause_decl`, `tsubst_omp_clauses`, `tsubst_omp_context_selector`, `tsubst_copy_asm_operands`, `tsubst_omp_for_iterator`, `tsubst_find_omp_teams`, `tsubst_omp_udr`.
- Decomposition/capture helpers: `tsubst_decomp_names`, `lookup_init_capture_pack`, `prepend_one_capture`.
- Statement and warning helpers: `dependent_operand_p`, `tsubst_stmt`, `tsubst_non_call_postfix_expression`.
- Template-argument and instantiation validation: `fold_targs_r`, `maybe_fold_fn_template_args`, `tsubst_call_args`, `check_instantiated_arg`, `check_instantiated_args`, `mark_template_arguments_used`, `recheck_decl_substitution`, `instantiate_alias_template`.
- Deduction helpers: `pack_deducible_p`, `check_non_deducible_conversions`, `forwarding_reference_p`, `maybe_adjust_types_for_deduction`, `conversion_may_instantiate_p`, `check_non_deducible_conversion`, `deducible_expression`, `deducible_array_bound`, `deducible_template_args`, `uses_deducible_template_parms`, `unify_one_argument`, `zero_r`, `array_deduction_r`, `try_array_deduction`, and the opening part of `type_unification_real`.

## Type And Function Substitution

`tsubst_function_type` substitutes a `FUNCTION_TYPE` or `METHOD_TYPE` except for the exception specification.  It handles late return types by substituting argument types first and temporarily injecting `this` into scope for trailing return type substitution.  It rejects array and function return types as deduction failure, then rebuilds the function or method type via `rebuild_function_or_method_type`.

`tsubst_exception_specification` handles both `noexcept` and dynamic exception specifications.  It can defer `noexcept` instantiation with `DEFERRED_NOEXCEPT` when substituting function-declaration types, combines old and new argument vectors for partially instantiated member templates, uses `cp_unevaluated` for immediate `noexcept` substitution, records unparsed noexcept instantiations for later parsing, and expands pack expansions in throw-type lists.

`tsubst_tree_list` recursively substitutes `TREE_PURPOSE`, `TREE_VALUE`, and `TREE_CHAIN`.  Purpose/value pack expansions can produce `TREE_VEC`s; the function then rebuilds the list by splicing all expanded elements in reverse order.  It reuses the original list when all fields are unchanged.

`tsubst_splice_scope` and `tsubst_splice_expr` are reflection/splice-aware substitution helpers.  They substitute reflection operands, call `splice`, preserve dependent splice flags, validate whether the splice is usable as a type/scope/expression/member access/template/argument-list splice, and build offset references for address-of member splices while temporarily disabling access checks.

## `tsubst` Control Flow

`tsubst` is the central non-expression substitution dispatcher.  It returns unchanged for null, error, fundamental types, translation units, and non-template contexts, and rejects template instantiations that expose TU-local entities.  It strips internal flags (`tf_tst_ok`, `tf_qualifying_scope`, `tf_fndecl_type`) into local booleans before dispatch.

Important branches:

- Declarations delegate to `tsubst_decl`, which is defined before this chunk.
- Typedef variants are reused or resolved through alias-template instantiation, class-scope template specializations, or local specializations.  If no instantiation exists, the typedef is stripped to its original type with qualifiers preserved.
- Class/union/enum template types substitute `TYPE_TI_ARGS` and call `lookup_template_class`; lambdas are special-cased by source location against `current_class_type`.
- Dependent integer domains substitute the max-bound expression and rebuild via `compute_array_index_type`.
- Template type, template-template, bound-template-template, and non-type parameter indexes either fetch a concrete argument, preserve argument packs for elementwise expansion, or reduce template-parameter levels during partial substitution.
- Pointer/reference substitution implements deduction-failure checks for pointer-to-reference, reference-to-void, reference-to-reference in strict C++98 mode, and qualified function types.  It applies C++ reference collapsing and late template attributes.
- Pointer-to-member substitution checks that the base is a class type and rejects member references or `void`; function member pointers are rebuilt through `build_memfn_type` and `build_ptrmemfunc_type`.
- Function/method types delegate to `tsubst_function_type` and then instantiate exception specifications through `tsubst_exception_specification`.
- Array substitution rebuilds the domain, rejects invalid element types, verifies type context and array size, preserves user alignment, and applies late attributes.
- `TYPENAME_TYPE` substitutes entering scopes, supports pack-expanded scopes, namespace-qualified splices, typename tag validation, and reapplication of cv-qualifiers.
- `UNBOUND_CLASS_TEMPLATE`, `TYPEOF_TYPE`, `DECLTYPE_TYPE`, `TRAIT_TYPE`, argument packs, `PACK_INDEX_TYPE`, `SPLICE_SCOPE`, and splice-derived `TEMPLATE_ID_EXPR` each have dedicated semantic rebuilding.

Expression-like tree codes such as `CALL_EXPR`, `ARRAY_REF`, and `SCOPE_REF` are asserted unreachable here, forcing callers to use `tsubst_expr` or specialized helpers.

## Qualified Names And Member Lookup

`tsubst_scope` and `tsubst_name` are small wrappers for substituting scope operands and terminal names with the right flags.

`filter_memfn_lookup` preserves the lookup result originally visible in an incomplete class context.  It records original visible functions, treats dependent `using` declarations conservatively, and filters a new specialization's member lookup result so later-declared members do not become visible after instantiation.

`tsubst_baselink` substitutes a dependent `BASELINK`: qualifying scope, object type, binfo type, optional explicit template arguments, and conversion-operator target type.  If the lookup becomes dependent in a deduction-guide context it returns a qualified name instead of resolving.  Otherwise it performs member lookup, optionally filters incomplete-class lookup results, marks single functions used, rebuilds template-id function sets, adjusts qualified lookup results, and preserves unqualified destructor virtual-dispatch behavior when needed.

`tsubst_qualified_id` substitutes `SCOPE_REF` qualified-ids.  It handles template-id terminal names, dependent scopes/namespaces by rebuilding `build_qualified_name`, non-dependent lookup through `lookup_qualified_name`, destructor syntax represented by `BIT_NOT_EXPR`, access checks, `mark_used`, variable template finishing, function template lookup, class-member adjustment, pointer-to-member/address handling, reference conversion, parenthesized-ref preservation, and source-location wrapping.

`maybe_dependent_member_ref` supports partial deduction-guide substitution.  When a type or declaration from the current instantiation has a substituted dependent class context, it rewrites it into a `SCOPE_REF`, `TYPENAME_TYPE`, unbound class template, or qualified name rather than prematurely looking up the member.

## OpenMP, OpenACC, And Statement Substitution

`tsubst_omp_clause_decl` substitutes clause declaration operands, including OpenMP iterators, array sections, doacross sink lists, and reference-unwrapping after `tsubst_stmt`.  Iterator substitutions create an OpenMP scope, copy iterator vector nodes, push substituted iterator declarations, and cache repeated iterator-list substitutions.

`tsubst_omp_clauses` copies and substitutes each OpenMP/OpenACC clause kind.  It covers declaration clauses, scalar expression clauses, reduction placeholders, aligned/gang/allocate/linear clauses, interop init preferences, no-op flags, mapper instantiation, `finish_omp_clauses`, and the combined `parallel for` clause channel via `omp_parallel_combined_clauses`.  For ordinary OpenMP regions it also repairs class member privatization and `this`-based member references after substitution.

`tsubst_omp_context_selector` substitutes metadirective/declare-variant context selectors, folds scores and trait properties when non-dependent, validates score and property expression types, wraps non-template trait expressions in cleanup points, and substitutes SIMD clause-list properties with `C_ORT_OMP_DECLARE_SIMD`.

`tsubst_omp_for_iterator` substitutes a single `OMP_FOR` iterator.  It handles range-for conversion, decomposition declarations, declaration expressions that need delayed initialization, member privatization for `this->field` loop variables, `auto` deduction, OpenMP class-type iteration variables, clause fixes for private/lastprivate/firstprivate/reduction conflicts, condition/increment rebuilding, original-declaration vectors, and range-for postprocessing.

`tsubst_stmt` is a superset dispatcher over statements and expressions.  It sets `input_location` from the original tree and preserves full-expression statement state.  It rebuilds:

- Statement lists, constructor initializers, returns including coroutine returns, expression statements, using directives, and assertion contracts.
- Declaration expressions, including labels, using declarations, capture proxies, `__PRETTY_FUNCTION__`, local variable instantiation, anonymous aggregates, decomposition names, VLA predeclaration, hard-register asm specs, OpenMP reduction bodies, and `cp_finish_decl`.
- All common control-flow statements: `for`, range-for, while, do, expansion statements, `if constexpr`/`if consteval`, compound statements, break/continue, switch/case/label/goto, asm, try/catch, local tag definitions, and static assertions.
- OpenACC/OpenMP executable constructs: kernels/parallel/serial/data, task, loop, simd, distribute, for, sections, masked/single/scope/teams/critical/taskgroup/scan, depobj, target/data/update/enter/exit, ordered, master/section/structured block, dispatch, atomic, metadirective, declare mapper, interop, and transactional memory.
- Expression-like fallback cases such as compound expressions, prediction annotations, annotate expressions, `MUST_NOT_THROW_EXPR`, and invalid unexpanded packs.

OpenMP target combined regions have extra host-evaluation logic for `num_teams` and `thread_limit`: non-constant clause operands are forced into target expressions and added as firstprivate target clauses before entering the target construct.

`tsubst_omp_udr` instantiates the artificial function body for `declare reduction`, expecting a compact statement list of `omp_out`, `omp_in`, combiner block, and optional initializer `omp_priv`/`omp_orig` pieces.

## Lambda Instantiation

`tsubst_lambda_expr` builds a new lambda for the current instantiation.  It first extends arguments with `LAMBDA_EXPR_EXTRA_ARGS`; if substitution is still templated or context is missing, it defers by copying the lambda and recording extra args.

For final instantiation it:

- Creates a new `LAMBDA_EXPR`, copies capture mode/location/consteval metadata, and records regeneration info.
- Substitutes capture initializers, expands capture packs, handles VLA captures by re-entering `add_capture`, instantiates capture fields, and deduces `auto` init-capture field types in `prepend_one_capture`.
- Builds and scopes the closure type, preserves namespace/class context for namespace-scope lambdas, records lambda discriminators, determines visibility, and registers capture members.
- Substitutes generic-lambda template parameters and the static function type while a dummy lambda `operator()` exists for capture lookup.
- Instantiates the real call operator as either a function template or function declaration, starts the lambda function body, registers field pack and parameter specializations, substitutes the saved body through `tsubst_stmt`, finishes the function, restores function context and `in_consteval_if_p`, reverses the capture list, and adds conversion operators when appropriate.
- Leaves the lambda scope, finishes the closure type, and inserts pending capture proxies.

The function mutates and relies on global/front-end state: `current_template_parms`, `processing_template_decl`, `current_function_decl`, `function_depth`, `cur_stmt_expr`, lambda scope stacks, local specializations, capture-proxy queues, and evaluation/consteval state.

## Expression Substitution

`tsubst_expr` is the semantic expression dispatcher.  It clears top-level-only flags (`tf_decltype`, `tf_no_name_lookup`), rejects TU-local exposure, optionally rewrites deduction-guide dependent member refs, and restores `input_location` on exit.

Major expression paths:

- Names: identifiers, using decls, conversion operators, template-id expressions, concepts, variable templates, component template-ids, and no-lookup terminal names.
- Unary/cast/addressing: indirect refs, mem refs, explicit and implicit conversions, bit casts, functional/static/dynamic/const/reinterpret casts, prefix/postfix operators, address-of, arrow, pseudo destructors, and parenthesized expressions.
- Binary and assignment-like operations: arithmetic/logical/comparison/member-pointer operators, pointer plus, compound assignments, conditional expressions, and warning suppression when original operands were dependent.
- Calls: qualified or unqualified callee substitution, ADL/Koenig lookup, dependent unqualified lookup diagnostics, thunk calls for generic lambdas, internal functions (`LAUNDER`, `VEC_CONVERT`, `SHUFFLEVECTOR`, `ASSUME`, `GOMP_DISPATCH`), offset-ref calls, ordinary `finish_call_expr`, explicit template argument folding, tail-call/operator-argument flags, and `__builtin_operator_new/delete` replaceability checks.
- Subscripting and sections: overloaded multi-index `operator[]`, ordinary array refs, and OpenMP array sections.
- Allocation/deallocation: placement/init argument list expansion, empty initializer pack handling, array bound substitution, `build_new`, and `delete_sanity`.
- Unevaluated and type-query contexts: `sizeof`, `alignof`, Objective-C encode, `noexcept`, `typeid`, `offsetof`, traits, requires-expressions, and structured-binding-size traits.
- Aggregates and constants: constructors with pack-expansion elements, compound literals, constants with substituted typedef-bearing types, strings/raw data, member pointer constants, folds, prediction/debug nodes, coroutine yield/await, statement expressions, lambdas, transactions, vector permutation, reflection, and splices.
- Local declarations and constants: function/parameter/variable references, local specializations, local externs in generic lambdas, `this` in NSDMI, late return type parameter dummies, local static/constant initialization, TLS wrapper calls, outer automatic variable capture/reference processing, enum constants, field lookup, overload sets, and template declarations.

The expression dispatcher calls many helpers defined outside this chunk, including overload resolution, name lookup, access checking, constant evaluation, reflection, Objective-C++ substitution, pack/fold substitution, and concept/requires handling.

## Template Instantiation And Argument Validation

`check_instantiated_arg` validates instantiated template arguments.  It recursively checks argument packs, rejects C++98 no-linkage types, rejects variably modified types, accepts class/alias templates, and requires integral/enumeration non-type arguments to be constant.  `check_instantiated_args` applies this to the innermost parameter arity and emits an instantiation context note on error.

`mark_template_arguments_used` marks entities referenced by non-type template arguments as used for primary-template instantiations.  It handles pointer/reference-to-decl expressions, pointer-to-member constants, and class NTTP objects by walking their initializers.

`recheck_decl_substitution` reruns type substitution for a failed specialization outside SFINAE to produce deferred access diagnostics.

`instantiate_template` is the main specialization builder.  It normalizes flags, lazy-loads modules state, handles clone templates by instantiating the abstract origin and finding the matching clone, augments innermost args with outer args if needed, checks the specialization table, replays saved access errors, validates arguments, defers access checks during declaration construction, pushes top-level and class contexts, handles variable-template partial specializations, substitutes the pattern with `tsubst_decl`, registers `DECL_TI_TEMPLATE`/`DECL_TI_ARGS`, records variable-template partial info and unknown array bounds, registers the specialization, sets module instantiation state, performs deferred access checks, clones alternate constructor/destructor entry points, and records access errors on the specialization for later diagnostics when in SFINAE.

`instantiate_alias_template` coerces arguments, checks constraints, pushes a template instantiation level, delegates to `instantiate_template`, and marks dependent alias-template specializations as dependent/structural when their expansion still contains an opaque dependent alias.

## Function Template Deduction

`fn_type_unification` is the externally visible deduction engine for function templates.  It supports call deduction, conversion-function deduction, and exact matching for explicit instantiation/specialization/function-address cases.  It strips inherited constructors for deduction, merges outer template arguments, tracks deduction recursion depth with `excessive_deduction_depth`, substitutes explicit template arguments under `tf_partial | tf_fndecl_type` when incomplete, marks explicit packs incomplete when more deduction can add elements, seeds `targs`, prepends return type to the argument list for non-call deduction, chooses parameter lists, invokes `type_unification_real`, checks template-template parameter bindings, checks concepts constraints before non-deducible conversions, instantiates the template, performs deferred access checks, verifies exact-match argument/return types for `DEDUCE_EXACT`, and returns the inheriting-constructor instantiation when needed.

`pack_deducible_p` determines whether a template parameter pack appears at the end of a function parameter pack and is therefore deducible.

`check_non_deducible_conversions` and `check_non_deducible_conversion` implement the DR 1391/CWG2369 post-deduction conversion checks for parameters that contain no deducible template parameters.  They can run in a non-instantiating early mode for concepts, cache conversions for later overload candidate construction, and distinguish exact, call, and conversion-function deduction diagnostics.

`forwarding_reference_p` identifies rvalue references to cv-unqualified template type parameters, with deduction-guide restrictions for synthesized class template deduction guides.

`maybe_adjust_types_for_deduction` applies standard deduction type adjustments: array/function decay and top-level cv stripping for non-reference parameters, forwarding-reference lvalue adjustment, reference removal and outer cv allowance, and the symmetric swap used for conversion-function deduction.

`conversion_may_instantiate_p` conservatively detects conversions that might invoke user-defined conversions by checking non-reference relatedness, converting constructors, and conversion functions.

`deducible_expression`, `deducible_array_bound`, `deducible_template_args`, and `uses_deducible_template_parms` implement a structural predicate for whether a type/expression contains template parameters in positions that participate in deduction.

`unify_one_argument` adjusts a single parameter/argument pair, handles overload sets as non-deduced contexts unless uniquely resolved, supports braced initializer deduction, short-circuits non-deducible parameters for later conversion checking, and delegates to the external `unify` routine.

`try_array_deduction` walks template parameters to deduce otherwise-undeduced type parameters from array bound parameter types via `array_deduction_r`.

`type_unification_real` begins the lower-level unification pass.  In the visible portion it resets non-default argument counts, walks parameter/argument lists, skips non-final parameter packs as non-deduced contexts, handles terminal parameter packs with `unify_pack_expansion`, reports too many/too few arguments, clears incomplete pack markers, attempts array-bound type deduction, delays dependent non-type parameters for another pass, fills undeduced packs as empty packs, and starts substituting default template arguments.  The function continues beyond line 25106.

## State And Dependencies

Key compiler state read or mutated in this chunk:

- Substitution and template state: `processing_template_decl`, `current_template_parms`, `local_specializations`, `in_template_context`, `excessive_deduction_depth`, template argument vectors and pack flags.
- Scope and lookup state: `current_binding_level`, `current_class_type`, `current_class_ptr`, `current_class_ref`, `current_function_decl`, nested class/namespace stacks, lambda scope/discriminator state, and access-check deferral stacks.
- Diagnostic/evaluation state: `input_location`, `cp_unevaluated_operand`, `c_inhibit_evaluation_warnings`, `cp_noexcept_operand`, `in_consteval_if_p`, warning sentinels, and SFINAE/complain flags.
- Statement-building state: `current_stmt_tree`, `cur_stmt_expr`, OpenMP privatization stacks, `omp_parallel_combined_clauses`, function context stack, and capture-proxy queues.
- Module and instantiation state: module lazy loading, specialization tables, instantiating module metadata, `DECL_TEMPLATE_INSTANTIATED`, and template instantiation level stack.

Major dependencies outside this chunk include `tsubst_decl`, `tsubst_template_args`, `tsubst_pack_expansion`, fold-expression substitution, requires-expression substitution, template argument coercion, template parameter/default-argument utilities, specialization table functions, `unify`/`unify_pack_expansion` and deduction diagnostics, parser/semantic builders (`finish_*`, `build_*`, `cp_*`), OpenMP/OpenACC semantic routines, access checking, name lookup, overload resolution, constraints/concepts, reflection/splice APIs, and Objective-C++ substitution.

## Risks And Edge Cases

- The same substitution code is used in SFINAE, diagnostics, partial instantiation, default arguments, lambdas, OpenMP clauses, and final instantiation.  Incorrect `complain` flag handling can either suppress required diagnostics or emit errors during deduction failure.
- `input_location`, unevaluated/evaluation-warning counters, access-check deferral, class/function scopes, and lambda/function context stacks must be restored on all exits.  Many paths return through macros or early error branches.
- Alias-template and typedef reuse has subtle interactions with opaque dependent aliases, structural equality, cv-qualification, and whether stripping a typedef changes deducibility.
- `maybe_dependent_member_ref` intentionally rewrites some current-instantiation references into qualified dependent forms for deduction guides.  Applying it too broadly can turn deduced contexts into non-deduced contexts; applying it too narrowly can force premature lookup.
- Incomplete-class member lookup is protected by `filter_memfn_lookup`; missing that filtering can make later members visible during instantiation when they were not visible at template definition time.
- OpenMP/OpenACC substitution has many clause-kind-specific operand layouts.  A new clause kind must be added to the correct switch branch and finalization context or it can ICE, mis-handle member privatization, or evaluate device/host expressions in the wrong place.
- `tsubst_lambda_expr` depends on capture proxies, local specializations, dummy operator creation/removal, nested function context, and generic-lambda template parameter scoping.  Errors here can surface as wrong capture fields, wrong ABI discriminator, or lookup failures inside lambda bodies.
- `tsubst_expr` redoes semantic analysis rather than simple tree copying.  Name lookup, ADL, operator overload resolution, warnings, and expression categories can change after substitution; preserving warning suppressions and parenthesized/reference wrappers is important for diagnostics and language rules.
- `fn_type_unification` and `type_unification_real` are sensitive to ordering: explicit argument coercion, incomplete pack marking, concept satisfaction, non-instantiating conversion checks, default argument substitution, access-check collection, and exact-match verification each happen at specific points to match C++ deduction rules and avoid unwanted instantiation.

## Unresolved Cross-Chunk References

- The chunk begins after earlier substitution helpers, notably `tsubst_arg_types`, `rebuild_function_or_method_type`, `tsubst_template_args`, `tsubst_pack_expansion`, `tsubst_decl`, argument-pack utilities, and many template parameter helpers.
- `tsubst_stmt` and `tsubst_expr` call numerous semantic functions from other C++ front-end files (`finish_*`, `build_*`, lookup, overload, OpenMP, constraints, reflection, Objective-C++), so detailed behavior of those builders is outside this chunk.
- `finish_expansion_stmt` is called for non-template `TEMPLATE_FOR_STMT` expansion but is defined much later in `pt.cc`.
- `unify`, `unify_pack_expansion`, and the deduction diagnostic helpers used by `unify_one_argument` and `type_unification_real` are declared before this chunk and defined after it.
- `type_unification_real` continues after line 25106; visible logic stops while checking substitution failure before retrying an undeduced dependent non-type parameter/default argument path.


### chunk_071185b4c3ab_0004 lines 25107-33165

# Chunk Research: chunk_071185b4c3ab_0004

Source: `sources/gcc/gcc/cp/pt.cc`
Line range: 25107-33165

## Scope Notes

This chunk starts inside the tail of template argument default handling in `type_unification_real` and ends immediately after the prologue of `convert_generic_types_to_packs`. It therefore contains complete implementations for most of the template deduction, instantiation, dependency, placeholder, concept, deduction-guide, CTAD, and `auto` deduction helpers listed below, but has boundary dependencies on earlier code for the caller-side unification setup and on the next chunk for the body of `convert_generic_types_to_packs`.

## APIs and Entry Points

Template deduction and unification:
- `resolve_overloaded_unification` deduces template arguments from an overloaded function expression or template-id and commits deductions only when a unique matching overload type is found, while accepting CWG2918 same-type multiple matches as a non-deducing success.
- `resolve_nondeduced_context` and `resolve_nondeduced_context_or_error` resolve overloaded template-ids in non-deduced contexts when explicit/default template arguments identify one specialization.
- `try_one_overload` performs deduction for a single overload candidate, guarding conflicts with explicit template arguments and preserving explicit pack entries.
- `try_class_unification`, `get_template_base`, `template_decl_level`, `check_cv_quals_for_unify`, and `template_parm_level_and_index` are low-level helpers used by `unify`.
- `unify_pack_expansion`, `unify_array_domain`, `pa_kind`, and the central static `unify` implement recursive type/template/expression unification for deduction.

Specialization ordering and binding:
- `more_specialized_fn`, `more_specialized_partial_spec`, `get_bindings`, `get_partial_spec_bindings`, `more_specialized_inst`, `most_specialized_instantiation`, `most_general_template`, and public `most_specialized_partial_spec` implement partial ordering and selection among function templates, explicit instantiation candidates, and class/variable template partial specializations.

Explicit instantiation and template body instantiation:
- `setup_explicit_instantiation_definition_linkage`, `mark_decl_instantiated`, `do_decl_instantiation`, `do_type_instantiation`, `template_for_substitution`, `always_instantiate_p`, `maybe_instantiate_noexcept`, `register_parameter_specializations`, `instantiate_decl`, and `instantiate_pending_templates` drive explicit and deferred instantiation of functions, static data members, classes, noexcept specifications, and pending template queues.
- Static helpers `mark_definable`, `mark_class_instantiated`, `regenerate_decl_from_template`, and `instantiate_body` mutate linkage, declaration shape, parameter declarations, initializers, function bodies, access scope, and instantiation bookkeeping.

Template substitution utilities:
- `tsubst_initializer_list`, `tsubst_enum`, and `get_mostly_instantiated_function_type` instantiate constructor mem-initializer lists, enum constants, and mostly-instantiated function types.
- Diagnostic state helpers `problematic_instantiation_changed`, `record_last_problematic_instantiation`, `current_instantiation`, and `instantiating_current_function_p` expose current instantiation state.

Dependency predicates:
- `invalid_nontype_parm_type_p`, `dependent_type_p`, `dependent_scope_p`, `dependentish_scope_p`, `dependent_namespace_p`, `value_dependent_expression_p`, `type_dependent_expression_p`, `type_dependent_object_expression_p`, `instantiation_dependent_uneval_expression_p`, `instantiation_dependent_expression_p`, `type_dependent_expression_p_push`, `any_type_dependent_arguments_p`, `any_type_dependent_elements_p`, `any_value_dependent_elements_p`, `dependent_template_arg_p`, `any_template_arguments_need_structural_equality_p`, `any_dependent_template_arguments_p`, `any_erroneous_template_args_p`, `dependent_template_p`, `dependent_template_id_p`, and `dependent_omp_for_p` classify dependent types, expressions, template arguments, OpenMP loops, and structural-equality requirements.
- Internal callbacks/helpers include `value_dependent_noexcept_spec_p`, `dependent_type_p_r`, `unknown_base_ref_p`, `instantiation_dependent_scope_ref_p`, `instantiation_dependent_r`, and `find_parm_usage_r`.

Typename, placeholder, concept, and CTAD support:
- `resolve_typename_type` tries to resolve a dependent `TYPENAME_TYPE` by peering into the currently open class/template scope.
- Placeholder creation APIs include `make_decltype_auto`, `make_auto`, `make_template_placeholder`, `template_placeholder_p`, `make_cast_auto`, `make_constrained_auto`, `make_constrained_decltype_auto`, and `make_auto_pack`, all based on `make_auto_1`.
- `start_concept_definition` and `finish_concept_definition` build and wrap `CONCEPT_DECL` nodes.
- `listify`, `listify_autos`, `auto_hash`, `dguide_name`, `dguide_name_p`, `deduction_guide_p`, `copy_guide_p`, `template_guide_p`, `builtin_guide_p`, `inherited_guide_p`, `type_targs_deducible_from`, `ctad_template_p`, `unparenthesized_id_or_class_member_access_p`, `do_auto_deduction`, `splice_late_return_type`, `is_auto`, `is_auto_r`, `type_uses_auto`, and `find_template_requirement` support initializer-list deduction, constrained `auto`, deduction guide naming/classification, alias/inherited CTAD, and `auto`/`decltype(auto)` substitution.
- Static CTAD builders include `set_inherited_guide_context`, `rewrite_template_parm`, `rewrite_tparm_list`, `build_deduction_guide`, `collect_ctor_idx_types`, `is_spec_or_derived`, `maybe_aggr_guide`, `alias_ctad_tweaks`, `inherited_ctad_tweaks`, `ctor_deduction_guides_for`, `deduction_guides_for`, and `do_class_deduction`.
- `convert_generic_types_to_packs` begins at line 33160 but its body is outside this chunk.

## Control Flow

The chunk opens by completing default template argument substitution for `type_unification_real`: it conditionally increments `processing_template_decl`, substitutes/default-converts arguments, restores `input_location`, captures deferred access checks, stores defaulted `targs`, records `NON_DEFAULT_TEMPLATE_ARGS_COUNT`, and may loop back through `again` when undeduced parameters become known.

Overloaded unification strips address, component, offset, and baselink wrappers, handles explicit template-ids by coercing explicit subargs and instantiating function templates, optionally instantiates `auto` return types and `noexcept`, and calls `try_one_overload`. Non-template overload sets are iterated similarly. If exactly one distinct overload type succeeds, temporary deductions are copied into `targs`; otherwise a nonzero `good` count returns success without committing deductions.

The `unify` control path is a large recursive switch over `TREE_CODE (parm)`. It handles early success/failure for error/unknown/`any_targ_node`, strips conversions in deducible expressions, processes braced initializer lists before general kind checking, rejects mismatched parameter/argument kinds, adjusts strict CV/derived flags, and then handles template type parms, template template parms, non-type template parms, pointer/reference/array/function/member-pointer/class cases, packs, constants, expressions, and non-deduced contexts. `RECUR_AND_CHECK_FAILURE` makes recursive failure propagation explicit. Pack expansion control uses a separate pass to seed explicit pack elements, unify each remaining argument against the expansion pattern, then reconcile old/new argument packs.

Specialization ordering repeatedly performs deduction in both directions. `more_specialized_fn` rewrites implicit object parameters for member/non-member comparisons, handles conversion operators by adding return types, strips references/top-level variants, compares pack expansions specially, tracks `lose1`/`lose2`, checks undeduced parameters by substituting `error_mark_node`, then uses constraints as a tiebreaker when parameter lists and signatures align. Class/variable partial specialization selection builds a candidate list from `DECL_TEMPLATE_SPECIALIZATIONS`, substitutes outer args when needed, filters by constraints, pairwise orders candidates, reports ambiguous candidates, and caches the selected partial info in `TI_PARTIAL_INFO`.

Instantiation control distinguishes declaration, class, and pending instantiation paths. Explicit declaration instantiation validates that a matching template specialization exists, handles `extern`, duplicate explicit instantiations, namespace checks, linkage/interface flags, and optionally calls `instantiate_decl`. Type instantiation completes the class, handles `extern`/`inline`/`static`, marks class interface/debug state, and recursively instantiates eligible data/function members and nested class template instantiations. `instantiate_decl` skips already-instantiated/specialized/defaulted cases, handles modules lazy pending loads, redirects clones to primaries, computes `external_p`, pushes a `tinst` level, chooses the substitution template, handles variable-template partial specializations, determines whether a definition exists, either queues/defer-substitutes or immediately calls `instantiate_body`, then restores access checks, instantiation level, and source location.

`instantiate_body` pushes top-level context, marks template arguments used, mutates declaration state to instantiated, optionally regenerates the declaration from the latest template pattern, instantiates variable initializers through `cp_finish_decl`, synthesizes defaulted methods, or starts/finishes a preparsed function body with local specialization mappings and statement substitution. It also preserves OpenMP privatization clauses and marks erroneous function state if new errors occur during instantiation.

Dependency analysis is mostly predicate-driven. Type dependence recurses structurally through pointer/member/function/array/template-id/pack/scope contexts and caches `TYPE_DEPENDENT_P`. Expression dependence first checks template mode and special always/never dependent forms, then dispatches on expression code for casts, new-expressions, scope refs, overloads, template-ids, constexpr variables, packs, reflection, requires, traits, calls, and generic operand recursion. Instantiation dependence uses `cp_walk_tree_without_duplicates` with `instantiation_dependent_r`, intentionally treating some unevaluated constructs, scope refs, statement expressions, requires expressions, and component refs as dependent for later substitution/access handling.

CTAD control builds deduction guides in layers. Constructor guides are synthesized from constructors plus default/copy guides and, in C++23, inherited constructor using-decls. Alias/inherited CTAD rewrites guide template parameter lists, deduces return-type bindings via `unify`, substitutes constraints and return types, and adds deducibility constraints where needed. `do_class_deduction` validates CTAD eligibility, delays deduction for dependent scopes/initializers, builds argument vectors from initializer form, resolves arguments, loads guide candidates from `deduction_guides_for`, prunes explicit guides for copy-initialization, optionally adds aggregate guides, runs overload resolution, emits diagnostics/warnings, and returns the deduced class type with the placeholder's cv-qualifiers.

`do_auto_deduction` is the main placeholder path. It delays on type-dependent initializers or undeduced decls, resolves non-deduced overloaded contexts, applies C++23 return-type lvalue-to-rvalue rules, dispatches class placeholders to CTAD, handles initializer-list `auto`, `decltype(auto)`, structured-binding array deduction, or general `type_unification_real` against an invented template parameter. It then checks placeholder constraints by constructing full template arguments from outer/current/lambda context, including a documented dummy-level hack for missing outer arguments, and substitutes the deduced type back into the original type, including special handling for level-0 placeholders.

## State and Mutation

Global/context state used or mutated in this chunk includes `processing_template_decl`, `input_location`, `current_template_parms`, `current_template_depth`, `current_tinst_level`, `last_error_tinst_level`, `pending_templates`, `last_pending_template`, `function_depth`, `module_kind`, `current_class_ptr`, `current_class_ref`, `current_function_decl`, `current_function_infinite_loop`, `cp_unevaluated_operand`, `at_eof`, and dialect/feature flags such as `cxx_dialect`, `flag_noexcept_type`, `flag_tm`, and `flag_reflection`.

Tree nodes are mutated extensively: `TREE_VEC_ELT` entries in template argument vectors, `NON_DEFAULT_TEMPLATE_ARGS_COUNT`, `ARGUMENT_PACK_ARGS`, `ARGUMENT_PACK_EXPLICIT_ARGS`, `ARGUMENT_PACK_INCOMPLETE_P`, `DECL_*` linkage/interface/instantiation/source-location/body/argument flags, `TREE_PUBLIC`, `TREE_TYPE`, `TYPE_CANONICAL`, `TYPE_DEPENDENT_P`, `TYPE_DEPENDENT_P_VALID`, `TYPE_RAISES_EXCEPTIONS`, class template flags, `DECL_INITIAL`, `DECL_ARGUMENTS`, `DECL_SAVED_TREE`, and deduction-guide metadata. Several paths temporarily override fields such as `TREE_VEC_LENGTH (old_args)` and `TEMPLATE_TYPE_LEVEL (auto_node)`.

RAII/sentinel-style state guards are important for correctness: `processing_template_decl_sentinel`, `push_access_scope_guard`, `deferring_access_check_sentinel`, `local_specialization_stack`, `auto_timevar`, `temp_override`, `make_temp_override`, `cp_evaluated`, and manual push/pop pairs for `push_tinst_level`, `push_access_scope`, `push_deferring_access_checks`, namespaces/classes, lambda scopes, and top-level context.

Caching appears in `TI_PARTIAL_INFO` for selected partial specializations, `TYPE_DEPENDENT_P_VALID` for dependency classification, the static `hash_set<tree>* fns` recursion guard inside `maybe_instantiate_noexcept`, and the GTY-deletable `dguide_cache` map from template to cached lookup/candidate pairs.

## Dependencies

This chunk depends on GCC C++ frontend tree infrastructure and many helpers declared elsewhere in `pt.cc` or neighboring C++ frontend files:
- Tree representation and predicates/macros: `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `TREE_VEC_*`, `TYPE_*`, `DECL_*`, `CLASSTYPE_*`, `TI_*`, `BINFO_*`, `BASELINK_*`, `PACK_EXPANSION_*`, `ARGUMENT_PACK_*`, `TEMPLATE_*`, `VAR_P`, `TYPE_P`, `CLASS_TYPE_P`, `TYPE_REF_P`, `OVL_P`, `DECL_P`, and many similar node predicates.
- Deduction/substitution helpers: `type_unification_real`, `fn_type_unification`, `tsubst`, `tsubst_expr`, `tsubst_decl`, `tsubst_arg_types`, `tsubst_template_arg`, `tsubst_constraint_info`, `tsubst_exception_specification`, `try_array_deduction`, `do_auto_deduction`, `coerce_template_parms`, `convert_template_argument`, `comp_template_args`, `template_args_equal`, `same_type_p`, and `canonicalize_type_argument`.
- Overload/lookup/constraints: `lkp_iterator`, `ovl_iterator`, `lkp_range`, `lookup_add`, `lookup_qualified_name`, `lookup_template_class`, `lookup_member`, `perform_dguide_overload_resolution`, `constraints_satisfied_p`, `more_constrained`, `get_constraints`, `set_constraints`, `diagnose_constraints`, `build_concept_check`, and concept/trait utilities.
- Instantiation/linkage/codegen: `push_tinst_level`, `pop_tinst_level`, `instantiate_template`, `instantiate_class_template`, `add_pending_template`, `retrieve_specialization`, `mark_needed`, `comdat_linkage`, `maybe_make_one_only`, `set_instantiating_module`, `rest_of_type_compilation`, `start_preparsed_function`, `finish_function`, `expand_or_defer_fn`, `cp_finish_decl`, `synthesize_method`, and OpenMP helpers.
- Diagnostics and language-mode helpers: `error`, `error_at`, `permerror`, `pedwarn`, `inform`, `auto_diagnostic_group`, `gcc_rich_location`, `maybe_add_include_fixit`, `warning`, `emit_diagnostic`, `ngettext`, dialect constants, and warning option identifiers.

## Risks and Edge Cases

The central risk in this chunk is subtle state leakage. Many functions manually increment/decrement `processing_template_decl`, mutate `input_location`, push/pop access or instantiation levels, and temporarily rewrite tree fields. Missed restoration can alter dependency classification, diagnostics, access checks, or later instantiation behavior far away from the original call.

Template argument pack handling is high risk. `unify_pack_expansion` reconciles explicit, incomplete, old, and new argument packs, has aggregate deduction candidate special handling, and temporarily overrides vector length in one branch. Off-by-one or stale explicit-pack metadata can change overload resolution or reject valid variadic templates.

`unify` intentionally treats many constructs as non-deduced success rather than failure. Changes to `pa_kind`, unknown overload handling, dependent expressions, array bounds, or cv/derived strict flags can silently alter overload ranking, partial ordering, CTAD, and `auto` deduction.

Explicit instantiation mutates linkage and emission flags (`DECL_EXTERNAL`, `DECL_NOT_REALLY_EXTERN`, `DECL_INTERFACE_KNOWN`, `TREE_PUBLIC`, class interface flags). Incorrect handling of `extern template`, anonymous/internal contexts, module-loaded pendings, or explicit-specialization overlap can produce duplicate symbols, missing emission, or wrong diagnostics.

`maybe_instantiate_noexcept` has recursive/self-dependent exception-spec handling, can synthesize methods, manipulates `current_class_ptr/ref`, and changes function types. It is sensitive to deferred parsing, cloned functions, access scopes, and `flag_noexcept_type`; failures degrade to `noexcept(false)` after diagnostics.

Dependency predicates are deliberately conservative in places, especially statement expressions, requires expressions, component refs with identifiers, reflection metafunctions, dependent scopes, and `noexcept` before C++17. Tightening or loosening them affects two-phase lookup, mangling, constant evaluation, access checks, and whether work is delayed to instantiation.

CTAD and alias/inherited guide rewriting rely on matching standard wording with implementation shortcuts. `alias_ctad_tweaks` contains specification-driven transformations plus comments noting approximations/FIXMEs; inherited guide lookup cache invalidation is explicitly incomplete. C++20/23 behavior, constraints, equivalent aliases, aggregate guides, explicit-guide pruning, and copy-list-initialization diagnostics are all sensitive.

`do_auto_deduction` includes a documented hack that pads missing template argument levels with empty dummy vectors before constraint satisfaction. The comment states it can still crash when constraints depend on missing levels, so callers that fail to provide complete outer arguments remain a known risk.

## Unresolved Cross-Chunk References

The start of this chunk is inside a larger `type_unification_real` implementation. The setup of `tparms`, `targs`, `parms`, `args`, `checks`, `full_targs`, `any_dependent_targs`, `saw_undeduced`, and the `again` label are defined in the previous chunk and are needed to fully describe default template argument deduction behavior.

Diagnostic helpers such as `unify_success`, `unify_invalid`, `unify_type_mismatch`, `unify_inconsistency`, `unify_no_common_base`, `unify_parameter_pack_inconsistent`, and related failure reporters are called throughout but are defined outside this visible range.

`type_unification_real`, `unify_one_argument`, `maybe_adjust_types_for_deduction`, `try_array_deduction`, `template_template_parm_bindings_ok_p`, `perform_dguide_overload_resolution`, and many substitution/lookup primitives are referenced but not defined in this chunk.

`convert_generic_types_to_packs` begins at lines 33160-33165 but its implementation continues into the next chunk. Only its purpose comment, signature, and initial reads of `current_template_parms`/`TMPL_PARMS_DEPTH`/`INNERMOST_TEMPLATE_PARMS` are visible here.



### chunk_caf7ba3ac3ab_0005 lines 33166-33932

# Chunk Research: chunk_caf7ba3ac3ab_0005

Source path: `sources/gcc/gcc/cp/pt.cc`
Line range: 33166-33932

## Scope

This chunk covers the final 767 lines of `pt.cc`. It starts inside `convert_generic_types_to_packs` after that function has already selected the innermost `current_template_parms`, and it runs through the end of the file, including `#include "gt-cp-pt.h"`.

The visible code is a set of late template-processing utilities:

- generic type parameter to parameter-pack rewriting for expansion statements or generic functions;
- registration and iteration helpers for declaration/type specialization hash tables;
- lowering of C++ expansion statements represented as `TEMPLATE_FOR_STMT`;
- validation/conversion support for `std::meta::reflect_constant`-style reflection constants;
- template-processing initialization/statistics;
- a small `CHECKING_P` selftest for `type_dependent_expression_p`.

## APIs And Entry Points

- `convert_generic_types_to_packs(tree parm, int start_idx, int end_idx)` is entered before the chunk begins. The visible part builds a replacement template-argument vector, rewrites selected current generic type parameters into type parameter packs, updates constraints, appends outer template arguments when nested, and returns `tsubst(parm, replacement, tf_none, NULL_TREE)`.
- `declare_integer_pack()` declares frontend builtin `__integer_pack(int)` as a constexpr const library function and marks it as `CP_BUILT_IN_INTEGER_PACK`.
- `walk_specializations(bool decls_p, void (*fn)(bool, spec_entry *, void *), void *data)` iterates either `decl_specializations` or `type_specializations` and invokes the callback for every hash entry.
- `match_mergeable_specialization(bool decl_p, spec_entry *elt)` probes the appropriate specialization hash table with `NO_INSERT` and returns the existing `spec` or `NULL_TREE`.
- `get_mergeable_specialization_flags(bool decl_p, tree tmpl, tree decl)` computes bit flags for whether a specialization is currently present in `DECL_TEMPLATE_INSTANTIATIONS` (`1`) and, for partial class specializations, `DECL_TEMPLATE_SPECIALIZATIONS` (`2`).
- `add_mergeable_specialization(bool decl_p, spec_entry *elt, tree decl, unsigned flags)` inserts an already-built specialization entry into the declaration or type specialization table, then conditionally restores instantiation and partial-specialization list membership according to `flags`.
- `finish_expansion_stmt(tree expansion_stmt, tree args, tsubst_flags_t complain, tree in_decl)` lowers a `TEMPLATE_FOR_STMT` expansion statement by determining its expansion kind, creating per-element declarations, substituting the body for each element, and rewriting exposed `break`/`continue` statements into labels and gotos.
- `convert_reflect_constant_arg(tree type, tree expr)` validates a reflection constant argument as a non-type template-parameter argument by calling `invalid_nontype_parm_type_p` and `convert_nontype_argument`.
- `init_template_processing()` creates the declaration/type specialization hash tables and declares `__integer_pack` for C++11 and later.
- `print_template_statistics()` prints specialization table size, element count, and collision statistics to `stderr`.
- Under `#if CHECKING_P`, `selftest::cp_pt_cc_tests()` runs `test_type_dependent_expression_p()`.

## Control Flow

`convert_generic_types_to_packs` visible flow:

- Allocates `replacement` with one slot per innermost template parameter.
- Copies arguments before `start_idx` unchanged from current parameter types.
- For each parameter in `[start_idx, end_idx)`, copies the original type, reduces its template parameter level, rewires type-decl/name/main-variant/canonical fields, marks it as `TEMPLATE_TYPE_PARAMETER_PACK`, and stores it in `replacement`.
- Mutates the existing template parameter node so `TREE_VALUE(node)` points at `TREE_CHAIN(t)`, replacing the old current parameter representation with the new pack form.
- If the old node has a concept constraint, asserts it is a concept check, replaces the first argument with the new pack type, wraps the constraint in a left unary `&&` fold with `UNKNOWN_LOCATION`, stores the fold back on the parameter, finds the same constraint in `TEMPLATE_PARMS_CONSTRAINTS(current_template_parms)`, and replaces that occurrence.
- Copies arguments after `end_idx`, prepends outer template arguments for nested template depths, and substitutes the target parameter.

Specialization helpers have direct table/list flow:

- `walk_specializations` performs a simple hash-table iteration with no filtering.
- `match_mergeable_specialization` is a read-only lookup.
- `get_mergeable_specialization_flags` scans `DECL_TEMPLATE_INSTANTIATIONS(tmpl)` for either `decl` or `TREE_TYPE(decl)` depending on `decl_p`; then, only when `TREE_TYPE(decl)` is a partial class-template specialization, scans `DECL_TEMPLATE_SPECIALIZATIONS(tmpl)`.
- `add_mergeable_specialization` inserts into the matching hash table. Duplicate declaration entries are checking-asserted impossible. Duplicate type entries are only accepted for constrained partial type specializations, where the new type's `TYPE_CANONICAL` is copied from the existing entry.

Expansion-statement lowering flow:

- `finish_expansion_stmt` reads `TEMPLATE_FOR_EXPR` and `TEMPLATE_FOR_DECL`, bailing out on prior errors. Decomposition declarations are encoded as a `TREE_VEC` whose element 0 is the range declaration and remaining elements are decomposition bindings.
- The function classifies the expansion as `esk_enumerating` for brace-enclosed initializers, `esk_iterating` for non-array range-like expressions accepted by range-for lookup, or `esk_destructuring` otherwise.
- For iterating expansions, it delegates range setup to `cp_build_range_for_decls`, then computes a constant expansion count by simulating `begin != end`, `++begin`, and a `ptrdiff_t` counter inside an immediate-context override. The count is accepted only if `cxx_constant_value` yields an unsigned host-wide integer.
- For destructuring expansions, it obtains the decomposition size with `cp_decomp_size`, creates an artificial `auto&&` holder initialized from the expansion expression, builds artificial decomposition declarations, and records whether the original expression was an lvalue for later rvalue casting.
- For each element index `i < n`, it opens a block, temporarily changes an enclosing `sk_template_for` binding level to `sk_block` to avoid redeclaration diagnostics during lowered-body replay, clones/substitutes the range declaration type and attributes, and computes the per-element initializer according to the expansion kind.
- Enumerating uses `CONSTRUCTOR_ELT(expansion_init, i)->value`.
- Iterating constructs an offset `i` converted to the `decltype(begin - begin)` type, builds `begin + offset`, deduces an artificial `__for_iter` type, declares/initializes `__for_iter`, and initializes the user declaration from `*__for_iter`.
- Destructuring initializes from the prebuilt decomposition declaration; for non-lvalue originals it casts through an rvalue reference to preserve move-like behavior.
- If the user declaration itself is a decomposition, new binding declarations are created for each binding name. Pack bindings receive a `TYPE_PACK_EXPANSION` whose pattern is a `DECLTYPE_TYPE` referring to the new binding declaration.
- The body is instantiated by registering local specializations from newly-created declarations back to the original parsed declarations, then calling `tsubst_stmt(TEMPLATE_FOR_BODY(...), targs, complain, ...)`. Outside template substitution (`args == NULL_TREE`), the function pushes a synthetic template-instantiation level with `targs = { i + 1 }` for diagnostics.
- After each lowered body, `expansion_stmt_find_bc_r` rewrites top-level `break` and `continue` relative to the expansion statement. Per-iteration `continue` labels are emitted immediately after that iteration body; a shared `break` label is emitted after the whole expansion.
- When lowering outside templates (`args == NULL_TREE`), the original range declaration and decomposition declarations are poisoned by setting `TREE_TYPE` to `error_mark_node` and clearing value expressions.

`expansion_stmt_find_bc_r` is a tree-walk callback that stops at nested loops, nested expansion statements, and types. It traverses non-body operands of nested loop/switch constructs but avoids rewriting `break` inside switches. Eligible `BREAK_STMT` and `CONTINUE_STMT` nodes are replaced with `GOTO_EXPR` nodes to lazily-created artificial labels marked with `LABEL_DECL_BREAK` or `LABEL_DECL_CONTINUE`.

The final initialization/statistics/selftest functions are straightforward: initialization allocates global hash tables; statistics prints current table counters; the selftest toggles `processing_template_decl` and asserts dependency behavior for unresolved identifiers, null/error operands, and location-wrapped `USING_DECL`.

## State And Invariants

- `decl_specializations` and `type_specializations` are global GC-managed hash tables created by `init_template_processing`. The general template is explicitly not stored in these tables.
- `spec_entry` hashing/equality and the `spec_entry` layout are defined outside this chunk. The visible code assumes `spec_entry` contains at least `tmpl`, `args`, and `spec`.
- `add_mergeable_specialization` relies on callers passing flags from `get_mergeable_specialization_flags` before module streaming or merge operations alter list membership.
- The type-specialization path tolerates duplicate constrained partial type specializations only by canonical-type unification; other duplicates are treated as checking failures.
- `convert_generic_types_to_packs` mutates `current_template_parms`, individual parameter nodes, their constraints, and the aggregate template requirements tree. It assumes the searched constraint is present: `find_template_requirement` is dereferenced without a null check.
- Expansion lowering mutates binding levels, creates artificial declarations, registers local specializations for substitution, appends statements to the current statement list via `add_stmt`, and can overwrite original parsed declarations with `error_mark_node` after non-template lowering.
- `finish_expansion_stmt` treats `args == NULL_TREE` as immediate lowering outside an existing template substitution and `args != NULL_TREE` as lowering during `tsubst_stmt`.
- For constexpr expansion declarations, generated range/iterator declarations are made readonly and sometimes static, matching helper behavior in `cp_build_range_for_decls`.
- Break label state persists across all iterations in a single `finish_expansion_stmt` call, while continue label state is reset for each lowered iteration.
- The selftest intentionally increments `processing_template_decl` manually and must decrement it before returning.

## Dependencies

- Template tree macros and node contracts: `TEMPLATE_FOR_DECL`, `TEMPLATE_FOR_EXPR`, `TEMPLATE_FOR_BODY`, `TEMPLATE_FOR_SCOPE`, and `TEMPLATE_FOR_INIT_STMT` are declared in `cp-tree.h`; `TEMPLATE_FOR_STMT` has five operands.
- Specialization table support depends on `spec_hasher`, `spec_hash_table`, `decl_specializations`, `type_specializations`, `DECL_TEMPLATE_INSTANTIATIONS`, `DECL_TEMPLATE_SPECIALIZATIONS`, `CLASSTYPE_TEMPLATE_INFO`, `CLASSTYPE_USE_TEMPLATE`, and module helpers such as `set_defining_module_for_partial_spec`.
- Module import/export code outside this chunk calls `get_mergeable_specialization_flags`, `match_mergeable_specialization`, `add_mergeable_specialization`, and `walk_specializations` to stream and reconstruct mergeable template specializations.
- Parser code outside this chunk constructs `TEMPLATE_FOR_STMT` nodes, packages decomposition declarations into `TREE_VEC`, and calls `finish_expansion_stmt` immediately outside templates. `tsubst_stmt` also calls `finish_expansion_stmt` when substituting expansion statements.
- Range and decomposition lowering depend on parser/semantic helpers including `cp_perform_range_for_lookup`, `cp_build_range_for_decls`, `build_range_temp`, `cp_decomp_size`, `fit_decomposition_lang_decl`, `lookup_decomp_type`, `unlowered_expr_type`, `cp_finish_decl`, and `do_auto_deduction`.
- Statement rewriting depends on `cp_walk_tree`, `TREE_CODE_LENGTH`, statement operand macros for loops/switches, label creation, and `build1_loc`/`build1`.
- Reflection users in `reflect.cc` call `convert_reflect_constant_arg` for `reflect_constant`, `reflect_object`, and `reflect_function`. A visible comment in `tree.cc` says another annotation path should eventually use it but currently avoids it due to crashes.
- Frontend startup calls `init_template_processing` from language-dependent initialization; statistics call `print_template_statistics`; C++ selftest dispatch calls `cp_pt_cc_tests`.
- `declare_integer_pack` depends on builtin IDs and frontend builtin registration: `push_library_fn`, `set_decl_built_in_function`, `BUILT_IN_FRONTEND`, and `CP_BUILT_IN_INTEGER_PACK`.

## Risks

- Chunk-boundary risk: line 33166 starts after `convert_generic_types_to_packs` has already initialized `current` and `depth`; the helper `find_template_requirement` and function comment are just before this chunk.
- Constraint mutation risk: `convert_generic_types_to_packs` edits a concept-check operand in place before wrapping it in a fold. If the same constraint tree is shared unexpectedly, this can affect other template requirement views.
- Null-dereference risk: the result of `find_template_requirement` is not checked before `*reqs = fold`; this relies on the template requirements tree containing the exact constraint pointer.
- Specialization duplicate risk: declaration duplicate insertion is only protected by checking assertions. Non-checking builds rely on upstream merge logic to avoid duplicates.
- Canonical-type risk: duplicate constrained partial type specializations are collapsed by copying `TYPE_CANONICAL`, so incorrect duplicate classification can make distinct types compare as the same.
- Expansion count risk: iterating expansion statements require a compile-time-computable distance from begin to end. If the synthetic loop does not fold to an unsigned host-wide integer, `n` remains zero and no body instances are emitted.
- Diagnostic-state risk: `finish_expansion_stmt` temporarily edits `current_binding_level->level_chain->kind`. Any early exit in the per-iteration body after this edit would need to preserve restoration; the visible control path restores after `cp_finish_decl`.
- Declaration lifetime risk: after non-template lowering, original parsed range/decomposition declarations are poisoned with `error_mark_node`; later users must rely on registered local specializations or lowered declarations, not the originals.
- Break/continue rewrite risk: the walker intentionally does not descend into nested loop bodies, nested expansion bodies, or switch bodies in the same way. Misclassification would change jump targets across lowered expansion boundaries.
- Reflection diagnostic risk: `convert_reflect_constant_arg` passes `tf_none`, so it generally returns `error_mark_node` without emitting the detailed diagnostics that `tf_error` would produce; callers convert that into reflection exceptions or generic failure paths.
- Selftest state risk: `test_type_dependent_expression_p` assumes `processing_template_decl` is initially false.

## Unresolved Cross-Chunk References

- The beginning of `convert_generic_types_to_packs` and `find_template_requirement` are immediately before the chunk and are needed to understand input setup and requirement-tree search details.
- Definitions of `spec_entry`, `spec_hasher::hash`, and `spec_hasher::equal` are earlier in `pt.cc`.
- The full implementation of `convert_nontype_argument`, `invalid_nontype_parm_type_p`, `do_auto_deduction`, `tsubst_stmt`, `register_local_specialization`, `push_tinst_level_loc`, and `local_specialization_stack` is outside this chunk.
- Parser construction of expansion statements, including syntax, initialization statement handling, and decomp vector ordering, is in `parser.cc` outside this file chunk.
- Module merge semantics for specialization flags and when duplicate constrained partial specializations arise are in `module.cc`.
- The reflection library semantics that motivate `convert_reflect_constant_arg` are in `reflect.cc`; this chunk only exposes the conversion hook.
- Generated GC marking/root metadata for this file is included via `gt-cp-pt.h` at the end, but the generated file contents are outside this chunk.

