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
