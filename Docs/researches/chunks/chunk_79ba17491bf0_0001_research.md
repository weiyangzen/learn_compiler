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
