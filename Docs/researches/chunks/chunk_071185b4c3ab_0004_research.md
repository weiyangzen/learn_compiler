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

