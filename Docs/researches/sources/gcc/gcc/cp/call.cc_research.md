# Research: sources/gcc/gcc/cp/call.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f6b27852c639_0001: lines 1-8361
- chunk_2f114ca0bd97_0002: lines 8362-15285

## Synthesized Findings

### chunk_f6b27852c639_0001 lines 1-8361

# Chunk Research: chunk_f6b27852c639_0001

Source path: `sources/gcc/gcc/cp/call.cc`  
Line range: 1-8361

## Scope

This chunk is the first large part of GCC C++ front-end overload-call handling. It defines the conversion-sequence model used by overload resolution, candidate construction and diagnostics, user-defined conversion selection, several public call-building entry points, overloaded operator resolution, conditional-expression semantics, and the beginning of `operator delete` selection. The chunk ends mid-function in `build_op_delete_call_1`, so the final deallocation fallback path and wrappers are outside this chunk.

## APIs And Data Structures

Primary local model:

- `enum conversion_kind` and `enum conversion_rank` define the implicit conversion sequence taxonomy and ordering used by overload resolution.
- `struct conversion` represents one step in an implicit conversion chain. Important state includes `kind`, `rank`, `user_conv_p`, `ellipsis_p`, `this_p`, `bad_p`, `need_temporary_p`, `base_p`, `rvaluedness_matches_p`, narrowing flags, `copy_init_p`, resulting `type`, union storage for `next`/`expr`/`list`, and `cand` for `ck_user`.
- `CONVERSION_RANK` and `BAD_CONVERSION_RANK` derive ranking while accounting for `bad_p`, ellipsis, and user-defined conversions.
- `struct rejection_reason`, `struct conversion_info`, and `enum rejection_reason_code` encode why a candidate was rejected: arity, explicit/template conversion mismatch, argument conversion failure, template unification failure, invalid copy constructor template, inherited constructor exclusion, constraint failure, or ignored candidates.
- `struct z_candidate` is the overload candidate record. It stores `fn`, optional implicit object `first_arg`, `args`, per-argument `convs`, `second_conv`, rejection reason, access and conversion paths, template metadata, warnings, linked-list `next`, viability state, and active lookup `flags`. Methods `rewritten()` and `reversed()` expose C++20 rewritten comparison state.
- `struct dealloc_info` near the end summarizes selected deallocation-function properties: `sized`, `aligned`, and `destroying`.

Memory/state management:

- `conversion_obstack`, `conversion_obstack_initialized`, `conversion_obstack_alloc`, `conversion_obstack_sentinel`, `alloc_conversion`, `alloc_conversions`, and `validate_conversion_obstack` manage short-lived overload-resolution allocations.
- Rejection records are allocated from the same obstack by `alloc_rejection` and specialized helpers such as `arity_rejection`, `arg_conversion_rejection`, `template_unification_rejection`, and `constraint_failure`.

Externally visible functions defined in this chunk include:

- Call/name basics: `check_dtor_name`, `build_addr_func`, `build_call_n`, `set_flags_from_callee`, `build_call_a`.
- Null/default argument helpers: `null_ptr_cst_p`, `null_member_pointer_value_p`, `sufficient_parms_p`, `remaining_arguments`, `conv_flags`.
- Conversion helpers exported within the front end: `strip_top_quals`, `reference_related_p`, `reference_compatible_p`, `handler_match_for_exception_type`, `good_conversion`, `type_decays_to`, `count_ctor_elements`.
- User and constant conversion entry points: `build_user_type_conversion`, `build_converted_constant_expr`, `build_converted_constant_bool_expr`.
- Argument and overload entry points: `resolve_args`, `perform_dguide_overload_resolution`, `build_new_function_call`, `build_operator_new_call`.
- Operator and expression entry points: `keep_unused_object_arg`, `build_op_call`, `build_conditional_expr`, `build_new_op`, `build_op_subscript`, `extract_call_expr`.
- Allocation/deallocation helpers: `aligned_allocation_fn_p`, `destroying_delete_p`, public wrapper `usual_deallocation_fn_p`.

Major static APIs in this chunk:

- Conversion construction: `build_conv`, `build_list_conv`, `build_aggr_conv`, `build_array_conv`, `build_complex_conv`, `build_identity_conv`, `build_ambiguous_conv`, `next_conversion`, `strip_standard_conversion`.
- Conversion search: `standard_conversion`, `direct_reference_binding`, `reference_binding`, `implicit_conversion`, `conditional_conversion`, `merge_conversion_sequences`.
- Candidate construction: `add_candidate`, `add_ignored_candidate`, `add_function_candidate`, `add_conv_candidate`, `build_builtin_candidate`, `add_builtin_candidate`, `add_builtin_candidates`, `add_template_candidate_real`, `add_template_candidate`, `add_template_conv_candidate`, `add_candidates`, `add_operator_candidates`.
- Candidate filtering/ranking setup: `splice_viable`, `any_strictly_viable`, `perfect_conversion_p`, `perfect_candidate_p`, `missing_conversion_p`.
- Diagnostics: `print_conversion_rejection`, `print_arity_information`, `print_z_candidate`, `print_z_candidates`, `implicit_conversion_error`, `print_error_for_call_failure`, `op_error_string`, `binop_error_string`, `op_error`.
- Expression-specific helpers: `build_this`, `equal_functions`, `add_list_candidates`, `maybe_init_list_as_array`, `maybe_init_list_as_range`, `prep_operand`, `op_is_ordered`.
- Deallocation-specific helpers: `second_parm_is_size_t`, `std_destroying_delete_t_p`, static `usual_deallocation_fn_p(tree, dealloc_info *)`, and partial `build_op_delete_call_1`.

## Control Flow

Basic call construction:

- `build_call_n` packages varargs into a temporary `tree *` and delegates to `build_call_a`.
- `build_call_a` canonicalizes the callee with `build_addr_func`, validates pointer-to-function shape, builds the `CALL_EXPR`, applies `set_flags_from_callee`, marks artificial/built-in library callees as used, validates exception specs, tags constructors, and rewrites empty class arguments into side-effect-preserving `COMPOUND_EXPR`s with `EMPTY_CLASS_EXPR`.
- `set_flags_from_callee` derives nothrow/abnormal-return metadata from callee declarations, callee types, and internal function flags, then updates `cp_function_chain`, `current_function_returns_abnormally`, and `TREE_NOTHROW`.

Conversion discovery:

- `implicit_conversion(to, from, expr, c_cast_p, flags, complain)` is the central conversion-sequence dispatcher.
- It sanitizes flags to the subset meaningful for conversion selection, suppresses hard errors during probing, reshapes braced class initializers for aggregates, and dispatches first to `reference_binding` for reference targets or `standard_conversion` otherwise.
- If that fails, it handles braced initializer conversions to `std::initializer_list`, `_Complex`, scalar single-element lists, arrays, aggregate classes, and finally user-defined conversions when either source or destination is class-like.
- `standard_conversion` builds a chain starting from `ck_identity`, adding array/function decay, rvalue/lvalue conversion, complex conversions, null pointer/member/nullptr conversions, pointer/integer extension conversions, pointer and pointer-to-member base/qualification/function-pointer conversions, boolean conversions, arithmetic promotions/conversions, vector conversions, and derived-to-base class conversions. It sets `bad_p` for accepted extensions or non-strict matches and propagates narrowing checks via `LOOKUP_NO_NARROWING`.
- `reference_binding` implements direct reference binding first, including bit-field/packed temporary handling, rvalue/lvalue-reference mismatch marking, compatibility checks, class conversion-function based direct binding, and fallback temporary binding. It can return `ck_deferred_bad` when `LOOKUP_SHORTCUT_BAD_CONVS` is active to avoid instantiating expensive bad conversions.
- `direct_reference_binding` wraps a conversion in `ck_ref_bind`, adding `ck_base` or `ck_qual` where ranking needs to distinguish direct reference binding to base subobjects or qualification-converted referents.
- List, aggregate, array, and complex conversion builders recursively invoke `implicit_conversion` or `can_convert_arg`, aggregate rank/bad/user flags, and attach the original constructor expression where conversion execution will need it later.
- `merge_conversion_sequences` replaces the identity endpoint of the second standard conversion sequence with a `ck_user` sequence, preserving bad/user markers and direct reference return type details.

Candidate construction and overload resolution:

- `add_candidate` appends a `z_candidate`, optionally swapping the first two conversions for reversed rewritten candidates so ranking sees them in source order.
- `add_function_candidate` checks arity before conversions, excludes inherited constructors in the relevant single-argument case, checks constraints, handles defaulted copy/move filtering, optionally shortcuts bad conversions, and computes each argument ICS. Viability is `1` for strict viable, `-1` for non-strict viable with bad conversions, and `0` for non-viable.
- `build_this_conversion` rewrites implicit object parameter types for member overload resolution, respecting ref-qualifiers and marking non-ref-qualified implicit object conversions with `this_p`.
- `add_conv_candidate` represents callable conversion-to-function cases by storing the conversion target type as the candidate function key and leaving the actual conversion function to be resolved later.
- `build_builtin_candidate`, `add_builtin_candidate`, and `add_builtin_candidates` synthesize built-in operator candidates from operand types, class conversion functions, enum/pointer/arithmetic cases, and operator-specific standard rules.
- `add_template_candidate_real` performs function-template argument deduction using `fn_type_unification`, with prechecks for artificial parameters, invalid copy-constructor templates, obvious arity mismatch, and early implicit object conversion failure. Successful instantiations are delegated to `add_function_candidate` or `add_conv_candidate`; failed deductions become rejection records used by diagnostics.
- `add_candidates` coordinates overload-set traversal. It filters non-converting constructors, list constructors, function multiversion non-defaults, rewritten comparison candidates blocked by corresponding `operator!=`, and template/non-template ordering. It first assumes a strict viable candidate will exist and may defer incomplete bad candidates into `bad_cands`; if none are strictly viable, it recomputes them without shortcutting.
- `splice_viable` partitions candidates into strictly viable, non-strictly viable, non-viable, and ignored, and decides whether any candidate counts as viable under strict or permissive handling.
- `perform_overload_resolution` is the shared overload engine for ordinary calls and deduction guides: normalize template-id operands, call `add_candidates`, splice by viability, then select with `tourney`.

User-defined conversions:

- `build_user_type_conversion_1` handles constructor and conversion-function candidates for copy/direct/list/reference conversion contexts. It collects constructors from the destination class and conversion functions from the source class, applies list-initialization rules via `add_list_candidates`, filters conversion functions based on return conversion requirements, then runs `splice_viable` and `tourney`.
- Ambiguous user conversions produce a `ck_ambig` second conversion and emit diagnostics if requested.
- Successful user conversions build a `ck_user` chain and merge it with the selected candidate's second standard conversion.
- `build_user_type_conversion` wraps this in an obstack sentinel and immediately executes the selected conversion via `convert_like`, returning `NULL_TREE` if no conversion exists or `error_mark_node` for ambiguity/errors.

Public call-building entry points:

- `resolve_args` validates all call arguments, rejects `void` expressions and invalid non-static member function uses, and forces single-function marking/deduction where needed.
- `build_new_function_call` resolves and builds namespace/static calls, using a fallback direct call path for a single non-viable non-template candidate so ordinary diagnostics can trigger.
- `perform_dguide_overload_resolution` resolves deduction guides and returns the selected guide declaration or `error_mark_node`.
- `build_operator_new_call` inserts the allocation size argument, optionally tries aligned overloads first, performs overload resolution in global scope, adjusts array cookie size after the selected allocation function is known, builds the call, and marks the underlying call as from new/delete.
- `build_op_call` resolves overloaded `operator()` and conversion-to-function candidates, with strict viability to preserve useful diagnostics. Static `operator()` still evaluates the object via `keep_unused_object_arg`.
- `build_op_subscript` is a specialized `operator[]` path. It resolves only member `operator[]`, uses strict viability, records selected overload, marks operator-call syntax/order flags on the call, and preserves object side effects for static `operator[]`.

Operator and conditional expression flow:

- `build_new_op` handles most overloadable operators except `new`, `delete`, call, and conditional expressions. It avoids overload resolution when neither operand has overload type, otherwise builds an argument vector, calls `add_operator_candidates`, splices, selects with `tourney`, and either builds an overloaded call or falls back to the built-in operation builder.
- `add_operator_candidates` adds namespace/ADL operators unless the operator must be member-only, adds member operators for class first operands, filters non-member enum-only candidates when neither operand is class, adds built-in candidates, and recursively adds C++20 rewritten comparison candidates for `==`, `!=`, relational operators, and `<=>`.
- Rewritten/reversed comparison handling in `build_new_op` swaps conversions back before building calls, warns for reversed recursive self-calls, verifies rewritten `operator==` returns `bool`, wraps `!=` as logical not, and builds comparisons against zero for `<=>` rewrites.
- Built-in fallback in `build_new_op` delegates to `cp_build_modify_expr`, `cp_build_indirect_ref`, `cp_build_binary_op`, `cp_build_unary_op`, `cp_build_array_ref`, or `build_m_component_ref`, with warnings for logical operators, bool comparisons, and tautological comparisons.
- `build_conditional_expr` implements C++ conditional-expression semantics: omitted middle operand extension, vector conditional special handling, contextual conversion of the first operand to `bool`, `void`/throw cases, class/glvalue mutual conversion attempts via `conditional_conversion`, overloaded conditional built-in candidate selection for class operands, rvalue forcing, usual arithmetic conversions, enum diagnostics, composite pointer/member pointer type computation, and final `COND_EXPR` construction with class temporary handling.

Diagnostics:

- `print_z_candidate` and `print_z_candidates` are the main candidate-note emitters. They special-case built-ins, conversions, near matches, ignored/deleted/reversed/rewritten candidates, inherited constructors, and rejection details.
- Template unification failures are stored without diagnostics during candidate construction and re-run with diagnostics when printing candidate notes.
- `op_error` centralizes operator failure messages and uses rich locations for binary operators when caret diagnostics are enabled.
- `implicit_conversion_error` provides direct conversion failure diagnostics and can trigger `maybe_show_nonconverting_candidate`.

Deallocation path covered before boundary:

- `aligned_allocation_fn_p`, `destroying_delete_p`, and `usual_deallocation_fn_p` classify allocation/deallocation signatures.
- `build_op_delete_call_1` starts by looking up class-specific deallocation functions unless global lookup is forced, otherwise falls back to namespace/block lookup. Placement delete matching is exact against the allocation function's post-first parameters. Non-placement selection filters usual deallocation functions, excludes destroying delete for constructor-failure cleanup, prefers destroying delete over non-destroying delete, applies aligned-delete preference based on new-extended alignment, and chooses sized vs unsized according to class scope, coroutine mode, completeness, array cookie needs, and `flag_sized_deallocation`.
- If a function has been selected before the chunk boundary, the code checks member access, allows deleted delete during new-expression cleanup to suppress cleanup calls, builds either a direct placement delete call or a normal argument vector including destroying token, size, and alignment arguments, then marks the underlying call as from new/delete unless it is destroying delete.

## State And Invariants

- Conversion and candidate objects are allocated from `conversion_obstack`. Most public overload entry points create a `conversion_obstack_sentinel` so temporary state is released after resolution.
- `conversion::u` is discriminated by `kind`; `has_next` and `next_conversion` enforce which conversion nodes use `u.next`. Direct field access would be risky outside these helpers.
- `bad_p` means the conversion can be represented but should make a candidate non-strictly viable or rejected depending on context. `ck_deferred_bad` means the exact bad conversion was intentionally not computed yet.
- `need_temporary_p` carries different meanings by `kind`: temporary materialization for reference/base binding, forced copy initialization for ambiguous/user conversions, and list-initialization memory in some contexts.
- `rvaluedness_matches_p` is significant for reference binding ranking and validity, especially implicit object parameters and conversion functions returning references.
- `LOOKUP_*` flags drive almost all behavior. Important flags in this chunk include `LOOKUP_ONLYCONVERTING`, `LOOKUP_NO_CONVERSION`, `LOOKUP_COPY_PARM`, `LOOKUP_NO_TEMP_BIND`, `LOOKUP_NO_RVAL_BIND`, `LOOKUP_NO_NARROWING`, `LOOKUP_SHORTCUT_BAD_CONVS`, `LOOKUP_LIST_INIT_CTOR`, `LOOKUP_LIST_ONLY`, `LOOKUP_REWRITTEN`, `LOOKUP_REVERSED`, and `LOOKUP_DEFAULTED`.
- Candidate viability uses three states, not a boolean. Code that treats `-1` as viable or non-viable must be context-sensitive.
- Reversed rewritten candidates have their first two conversions swapped in `add_candidate` for ranking and swapped back in `build_new_op` before building the call.
- `build_call_a`, `build_operator_new_call`, `build_new_op`, and `build_op_subscript` may set flags on underlying `CALL_EXPR`s; callers relying on call metadata should use `extract_call_expr` because conversion/reference wrappers may surround the call.
- Several diagnostics are gated by `complain` flags. Candidate building often suppresses `tf_error` while probing, then stores enough data to replay diagnostics later.
- Language mode and option globals strongly influence behavior: `cxx_dialect`, `flag_concepts`, `flag_new_inheriting_ctors`, `flag_tm`, `flag_coroutines`, `flag_permissive`, `flag_sized_deallocation`, `aligned_new_threshold`, `flag_strong_eval_order`, warning flags, and template-processing globals.

## Dependencies

Internal dependencies within this chunk:

- `implicit_conversion` depends on `standard_conversion`, `reference_binding`, braced-init conversion builders, `build_user_type_conversion_1`, `is_std_init_list`, and `is_list_ctor`.
- `reference_binding` depends on `reference_related_p`, `reference_compatible_p`, `direct_reference_binding`, `build_user_type_conversion_1`, `implicit_conversion`, and `merge_conversion_sequences`.
- Candidate constructors depend heavily on conversion builders and rejection helpers.
- Public call/operator entry points depend on `resolve_args`, `add_candidates`, `splice_viable`, `tourney`, `build_over_call`, and `convert_like`.

External GCC front-end dependencies visible from includes and calls:

- Tree representation and builders from GCC core and C++ front end: `tree`, `TREE_CODE`, `TREE_TYPE`, `build*`, `fold_build*`, `cp_build_*`, `lookup_*`, `ovl_*`, `BASELINK_*`, `TYPE_*`, `DECL_*`.
- Template machinery: `fn_type_unification`, `instantiate_type`, `instantiate_class_template`, `uses_template_parms`, `make_tree_vec`, `DECL_TEMPLATE_INFO`, `primary_template_specialization_p`.
- C++ semantic helpers: `same_type_p`, `reference_*`, `DERIVED_FROM_P`, `lookup_base`, `constraints_satisfied_p`, `diagnose_constraints`, `perform_or_defer_access_check`, `mark_used`, `mark_single_function`, `maybe_constant_init`.
- Diagnostics and i18n: `error_at`, `warning_at`, `pedwarn`, `permerror`, `inform`, `inform_n`, `auto_diagnostic_group`, `auto_diagnostic_nesting_level`, `gcc_rich_location`, `binary_op_rich_location`, gettext macros.
- Runtime lowering helpers: `build_over_call`, `convert_like`, `convert_like_with_context`, `build_cxx_call`, `cp_build_function_call_vec`, `cp_build_binary_op`, `cp_build_unary_op`, `coro_validate_builtin_call`.
- Allocation/delete semantics depend on global nodes such as `size_type_node`, `ptr_type_node`, `align_type_node`, `std_node`, and option state such as `aligned_new_threshold`.

## Risks And Edge Cases

- The obstack lifetime model assumes all conversion/candidate data is used only within the sentinel scope. Returning candidate internals or storing them beyond scope would be invalid.
- `LOOKUP_SHORTCUT_BAD_CONVS` avoids instantiation cost, but it creates deliberately incomplete candidates. `missing_conversion_p` and the `bad_cands` retry path in `add_candidates` are essential to avoid changing overload results when no strict candidate exists.
- Many functions intentionally treat extension-accepted conversions as `bad_p` rather than rejecting them immediately. Diagnostics, SFINAE contexts, and `-fpermissive` can therefore observe different viability behavior.
- Reference binding is dense and subtle: bit-fields, packed fields, rvalue references to lvalues, lvalue references to rvalues, function references, list-initialization, conversion functions, and temporary binding all share the same `conversion` representation with flag-dependent meaning.
- Rewritten comparison handling mutates candidate conversion order for ranking. Missing the swap-back path before call construction would generate wrong calls or diagnostics.
- `build_conditional_expr` has several early exits and recursively calls itself for vector scalar inference. Changes here can affect both scalar C++ semantics and GNU vector extensions.
- Template diagnostics are intentionally delayed and replayed. Incorrectly emitting errors during probing can break SFINAE or produce duplicate diagnostics.
- `build_operator_new_call` adjusts the size argument after overload resolution when an array cookie is needed. Consumers must not assume the initial `args[0]` remains the final allocation size.
- Deallocation function selection is not ordinary overload resolution. Treating `operator delete` like a normal call would violate placement delete, sized delete, aligned delete, and destroying delete rules.
- The chunk ends at line 8361 inside `build_op_delete_call_1`; reasoning about no-match deallocation fallback, global-delete retry after excluded destroying delete, and public delete wrappers requires the next chunk.

## Unresolved Cross-Chunk References

Definitions declared or used here but outside this chunk include:

- Candidate ranking and final selection: `compare_ics`, `maybe_handle_ref_bind`, `maybe_handle_implicit_object`, `source_type`, `add_warning`, `joust`, and `tourney` are declared near the top or called here but defined after this chunk.
- Conversion execution and call emission: `convert_like`, `convert_like_with_context`, `build_temp`, `build_over_call`, and `build_cxx_call` are declared or called here but their detailed behavior is after the chunk or elsewhere.
- Later call/member APIs: `build_special_member_call`, `build_new_method_call`, `can_convert`, `can_convert_arg`, `perform_implicit_conversion`, `initialize_reference`, and dangling-reference/list-constructor helpers are outside this range.
- `build_op_delete_call_1` continues beyond line 8361, and wrappers such as `build_op_delete_call` and coroutine-specific delete helpers are outside this chunk.
- `maybe_warn_class_memaccess` is declared in this chunk but defined later.
- Several helpers are external to `call.cc` or in other GCC front-end files: name lookup, access control, template substitution, constraint handling, rich diagnostics, coroutine validation, and low-level tree construction.



### chunk_2f114ca0bd97_0002 lines 8362-15285

# Chunk Research: chunk_2f114ca0bd97_0002

Source path: `sources/gcc/gcc/cp/call.cc`
Line range: 8362-15285

## Scope Summary

This chunk is the back half of GCC C++ front-end overload-call handling. It starts at the tail of `build_op_delete_call_1`, then defines public and internal helpers for access diagnostics, conversion execution, argument/default-argument conversion, construction of overloaded calls and special member calls, overload candidate ranking, conversion-query entry points, and reference temporary lifetime extension. It ends the source file with small predicates for initializer-list/list constructors and diagnostic helpers for explicit conversion candidates and reference-parameter binding.

The chunk is not self-contained: most data structures (`conversion`, `z_candidate`, rejection reasons, overload lists), candidate creation, implicit conversion sequence construction, and diagnostic printers are declared or implemented earlier in `call.cc` or in GCC C++ front-end headers.

## APIs And Responsibilities

### Deallocation, Access, And Temporary Helpers

- `build_op_delete_call` and `build_coroutine_op_delete_call` wrap `build_op_delete_call_1`, passing the coroutine flag as false or true. The chunk begins inside the preceding implementation, so the matching search/deallocation-selection logic is outside this chunk.
- `complain_about_access` emits private/protected/inaccessible diagnostics for inaccessible declarations, optionally using a precomputed `access_kind`.
- `build_temp` initializes a temporary of a requested class type through `build_special_member_call`, with special handling for packed fields, already-materialized calls, warning/error count deltas, and copy-constructor diagnostics.
- `get_fndecl_argument_location`, `maybe_inform_about_fndecl_for_bogus_argument_init`, `conversion_null_warnings`, `maybe_print_user_conv_context`, and `maybe_warn_array_conv` provide conversion-related diagnostics and notes.
- `maybe_adjust_type_name` inserts a `NOP_EXPR` only where needed to preserve typedef-facing result types for scalar rvalues.

### Conversion Execution

- `convert_like_internal` is the central executor for a precomputed `conversion` chain. It handles:
  - bad conversion diagnostics, including excess braces, `nullptr_t` to `bool`, extended floating-point conversion-rank diagnostics, user-defined conversion failures, reference-binding failures, and function-argument notes;
  - user-defined conversion calls through `build_over_call`;
  - identity conversion, initializer-list conversion, aggregate and complex aggregate conversion;
  - recursive execution of chained conversions via `next_conversion`;
  - rvalue/decay conversion, base conversion, class temporary construction, reference binding, function-pointer, qualification, pointer, and pointer-to-member conversions;
  - narrowing checks and final scalar conversion through `cp_convert_and_check` or `cp_convert`.
- `convert_like` wraps `convert_like_internal` and, in templates, may replace unsafe conversions with `IMPLICIT_CONV_EXPR` to defer code generation-sensitive work until instantiation.
- `convert_like_with_context` and the simpler overload of `convert_like` preserve argument context for diagnostics.
- `conv_unsafe_in_template_p` defines which conversions are too concrete to perform while processing a template.

### Varargs, Default Arguments, And Argument Passing

- `convert_arg_to_ellipsis` implements default argument conversions for arguments passed through `...`, including floating and integral promotions, `nullptr_t`, scoped enum ABI compatibility, decay conversions, and conditionally-supported non-trivial class handling by invisible reference.
- `build_x_va_arg` validates `va_arg`, rejects reference target types, supports non-trivial classes via invisible reference, and wraps class results in `TARGET_EXPR`.
- `cxx_type_promotes_to` computes the type that would result from ellipsis default promotions.
- `default_arg_context`, `push_defarg_context`, and `pop_defarg_context` track recursive default-argument evaluation.
- `convert_default_arg` substitutes template default arguments, disables access checks at the declaration point, copies target expressions, initializes the parameter, converts for ABI argument passing, and detects recursive default arguments.
- `type_passed_as` and `convert_for_arg_passing` implement ABI-oriented passing rules, including addressable class types by invisible reference, bit-field widening, parameter ABI warnings, packed member address warnings, and target-expression elision.
- `magic_varargs_p` identifies builtins whose variadic arguments receive special or reduced conversions.

### Function Versioning And Copy-Elision Helpers

- `get_function_version_dispatcher` returns the target-provided dispatcher for a versioned function and diagnoses missing default versions.
- `mark_versions_used` marks all semantically identical function versions reachable from a dispatcher as used.
- `call_copy_ctor`, `base_ctor_for`, `make_base_init_ok`, `unsafe_return_slot_p`, `init_by_return_slot_p`, `unsafe_copy_elision_p`, `unsafe_copy_elision_p_opt`, and `make_safe_copy_elision` support C++17 copy-elision decisions, especially for potentially-overlapping subobjects, base subobjects, inherited constructors, and ABI tail-padding hazards.
- `conv_is_prvalue`, `conv_binds_ref_to_prvalue`, `expr_represents_temporary_p`, `conv_binds_ref_to_temporary`, and `ref_conv_binds_to_temporary` inspect conversion chains for temporary/reference binding behavior.

### Call Construction

- `build_trivial_dtor_call` emits either a void conversion or an object-end clobber for trivial destructors, depending on `flag_lifetime_dse`.
- `in_immediate_context` and `immediate_invocation_p` identify immediate function invocation contexts for `consteval` behavior.
- `build_over_call` converts overload-resolution winner `z_candidate` into an actual call expression. It handles template-only lightweight calls, candidate warnings, deleted/inherited function checks, access checks, speculative lookup, explicit object/implicit object arguments, constructor artificial parameters, VTT arguments, default arguments, ellipsis, builtin argument warnings, inherited-constructor ellipsis restrictions, copy/move constructor and assignment elision, trivial special members, virtual calls, `mark_used`, builtins that write class memory, and final `build_cxx_call` invocation.
- `build_cxx_call` is the low-level call builder after overload resolution and conversion. It builds the raw call, checks builtin arguments, handles `__builtin_clear_padding`, contract wrapping, complete-result requirements, class prvalue materialization, ABI warnings, and reference result conversion.
- `in_charge_arg_for_name`, `check_self_delegation`, and `build_special_member_call` construct calls to constructors, destructors, and assignment operators, including base conversion, dummy-object complete construction, C++17 same-type prvalue initialization bypass, VTT insertion, and delegating-constructor self checks.
- `build_new_method_call` resolves and builds `instance.fn(args)` calls. It dismantles `BASELINK`, resolves arguments, handles direct constructor calls, aggregate/list/paren initialization fallbacks, candidate creation (`add_list_candidates` or `add_candidates`), viability filtering, tournament selection, pure virtual warnings, dummy-object/lambda `this` capture, static-member object evaluation, destructor return normalization, and template non-dependent call reconstruction.

### Candidate Ranking

- `is_subseq`, `is_properly_derived_from`, `maybe_handle_implicit_object`, `maybe_handle_ref_bind`, `conv_get_original_expr`, `nelts_initialized_by_list_init`, and `conv_binds_to_array_of_unknown_bound` are helpers for conversion-sequence comparison.
- `compare_ics` implements `[over.ics.rank]` ordering for implicit conversion sequences. It compares badness, implicit-object/reference conversion normalization, list and aggregate initialization, standard/user/ellipsis ranks, subsequences, scalar/complex/floating-point conversion ranks and subranks, pointer and pointer-to-member hierarchy conversions, qualification signatures, reference binding rank, array-of-unknown-bound rules, and fixed-underlying enum promotions.
- `source_type` and `add_warning` support deferred warning emission from candidate comparisons.
- `joust_maybe_elide_copy`, `class_of_implicit_object`, `reversed_match`, `cand_parms_match`, and `sfk_copy_or_move` support special overload tie-breakers.
- `joust` implements candidate-vs-candidate overload ordering. It first accounts for viability, same-function pseudo-candidates, deleted defaulted move operations, per-argument `compare_ics`, sign-promotion and reversed-operator diagnostics, second conversion sequences, copy/move explicit conversion penalties, C++17 copy-elision preferences, non-template over template, template partial ordering, constraints, rewritten/reversed candidates, deduction guides, inherited constructors, builtin candidates, multiversion priority, default-argument mismatches, and GCC's non-pedantic worst-conversion extension.
- `tourney` runs a one-pass-plus-verification tournament over viable candidates, moving the winner to the front when one candidate is strictly best.

### Public Conversion And Initialization Entry Points

- `can_convert`, `can_convert_standard`, `can_convert_arg`, and `can_convert_arg_bad` query whether implicit or standard conversions exist, with access checks deferred/discarded for speculative tests.
- `build_implicit_conv_flags` builds an `IMPLICIT_CONV_EXPR` and records direct-init and braced-init flags.
- `perform_implicit_conversion_flags`, `perform_implicit_conversion`, and `perform_direct_initialization_if_possible` expose conversion execution for callers outside overload ranking. They call `implicit_conversion`/`reference_binding`, build deferred template conversions when needed, and otherwise use `convert_like`.
- `initialize_reference` performs reference initialization using `reference_binding`, including C++20 aggregate paren-init retry, conversion execution, and targeted diagnostics.

### Reference Lifetime And Dangling Diagnostics

- `make_temporary_var_for_ref_to_temp` creates lifetime-extension temporaries, with special linkage/mangling for static or thread-local reference initializers.
- `set_up_extended_ref_temp` creates and initializes the backing variable for a lifetime-extended temporary, handles recursive extension, constant initialization, cleanup registration, conditional cleanup guards, and static/thread-local aggregate registration.
- `std_pair_ref_ref_p`, `class_has_reference_member_p`, `class_has_reference_member_p_r`, `no_dangling_p`, and `reference_like_class_p` identify reference-like classes and attributes for dangling-reference analysis.
- `do_warn_dangling_reference` recursively detects calls returning references or reference-like wrappers that may expose temporaries bound to reference parameters.
- `maybe_warn_dangling_reference` issues `-Wdangling-reference` diagnostics for reference or `std::pair<const T&, const T&>` initializers.
- `prevent_lifetime_extension` turns target-expression prvalues into xvalues in contexts where extension should not apply.
- `extend_ref_init_temps_1`, `extend_temps_r`, `extend_all_temps`, and `extend_ref_init_temps` implement lifetime extension for references, `std::initializer_list`, aggregate members, conditional expressions, pointer-to-member/member/array subobjects, and C++23 range-for temporary extension.
- `type_has_extended_temps` predicts whether an initializer type may contain reference or initializer-list temporaries needing extension.
- `is_std_init_list` and `is_list_ctor` recognize `std::initializer_list` types and list constructors.
- `maybe_show_nonconverting_candidate` reports explicit conversion functions skipped under `LOOKUP_ONLYCONVERTING`.
- `conv_binds_to_reference_parm_p` detects user-defined conversions whose selected candidate binds the original expression to a reference parameter.

## Control Flow

The dominant flow is: earlier code builds candidate lists and conversion sequences; this chunk ranks candidates (`compare_ics`, `joust`, `tourney`), then materializes the chosen candidate with `build_over_call`, which recursively converts each argument through `convert_like_with_context`, normalizes ABI argument passing via `convert_for_arg_passing`, and delegates low-level call construction to `build_cxx_call`.

Conversion execution is recursive over linked `conversion` nodes. `convert_like_internal` handles the current node before or after recursively executing `next_conversion`, depending on conversion kind. User-defined conversions re-enter overload-call construction through `build_over_call`; reference binding may synthesize temporaries, take addresses, and convert pointers to references; class rvalue/base conversions may call constructors through `build_temp`.

Special-member construction flows through `build_special_member_call` into `build_new_method_call`, then through candidate generation/ranking and finally `build_over_call`. Some C++17 same-type prvalue construction cases bypass overload resolution and emit direct initialization expressions.

Temporary lifetime extension happens after initialization expressions are formed. `extend_ref_init_temps` dispatches either narrow reference/initializer-list extension or C++23 range-for all-temporary extension. `set_up_extended_ref_temp` can recursively walk nested initializers before registering the new temporary and cleanup.

## State And Side Effects

- Diagnostics mutate global warning/error counters and use `auto_diagnostic_group`, `pedwarn`, `permerror`, `inform`, and warning suppression flags.
- `default_arg_context` is a GC-tracked global vector used as a recursion guard for default arguments.
- Conversion and candidate warning data are allocated on the conversion obstack; `conversion_obstack_sentinel` bounds many speculative uses.
- `build_over_call` mutates candidate/conversion state, including setting `conv->user_conv_p`, modifying `cand->first_arg` after dummy-object resolution, and emitting deferred warnings recorded by `add_warning`.
- Several routines mark declarations/functions as used (`mark_used`, `TREE_USED`, `mark_versions_used`) and adjust deprecated/unavailable warning state.
- Copy-elision helpers can rewrite `AGGR_INIT_EXPR_FN` to a base constructor and mark that constructor used.
- Call construction mutates TREE flags such as `ADDR_EXPR_DENOTES_CALL_P`, `CALL_EXPR_ORDERED_ARGS`, `TREE_NO_WARNING`, `TARGET_EXPR_LIST_INIT_P`, `TARGET_EXPR_DIRECT_INIT_P`, `TARGET_EXPR_ELIDING_P`, and cleanup-related flags.
- Lifetime-extension code creates new `VAR_DECL`s, assigns linkage/assembler names, pushes declarations/scopes, registers destructors/cleanups, updates static or TLS aggregate lists, and may set constexpr/constant-initialization metadata.
- Builtin checking can constant-fold argument values in `argarray` before validating builtin argument contracts.

## Dependencies

This chunk depends heavily on earlier `call.cc` definitions for:

- `conversion` allocation/building, `implicit_conversion`, `reference_binding`, `direct_reference_binding`, `strip_standard_conversion`, `build_identity_conv`, `build_list_conv`, `build_user_type_conversion_1`, `build_user_type_conversion`, candidate construction (`add_candidates`, `add_list_candidates`), viability filtering (`splice_viable`), and candidate printing.
- `z_candidate` fields such as `fn`, `args`, `first_arg`, `convs`, `second_conv`, `template_decl`, `flags`, `viable`, `warnings`, `conversion_path`, and reversed/rewritten helpers.
- Overload-list and baselink handling (`OVL_*`, `BASELINK_*`), tree constructors, class hierarchy queries, access-check helpers, template substitution, and type-comparison helpers from GCC C++ front-end headers.
- Diagnostic infrastructure (`gcc_rich_location`, range labels, warning options, diagnostic groups), global parser/semantic state (`processing_template_decl`, `current_function_decl`, `current_class_ref`, `current_binding_level`, `in_consteval_if_p`, `cp_unevaluated_operand`, `cp_noexcept_operand`), and target hooks (`targetm.get_function_versions_dispatcher`, `targetm.compare_version_priority`).
- Lifetime and declaration machinery (`create_temporary_var`, `pushdecl`, `layout_decl`, `rest_of_decl_compilation`, `register_dtor_fn`, `cxx_maybe_build_cleanup`, mangling helpers, cleanup-level helpers).

## Risks And Edge Cases

- The chunk begins mid-function, so deallocation diagnostics at the start depend on previous control flow, especially `alloc_fn`, `placement`, and `excluded_destroying`.
- `convert_like_internal` is a high-risk convergence point: conversion ranking assumptions, template deferral, diagnostics, copy elision, reference binding, initializer-list conversion, and narrowing checks all meet here. Small changes can affect both overload selection and emitted trees.
- Template handling is deliberately less eager. Incorrectly materializing `TARGET_EXPR`, `CALL_EXPR`, or address-of-temporary forms during `processing_template_decl` can break substitution or instantiate different semantics.
- Copy-elision logic relies on ABI-sensitive notions of potentially-overlapping subobjects, tail padding, base constructors, and invisible references. `unsafe_return_slot_p` and `make_base_init_ok` are conservative because wrong elision can corrupt overlapping storage.
- `build_over_call` combines semantic checks with tree lowering. Its argument indexing must stay synchronized across constructors, explicit object member functions, implicit object member functions, default args, VTT args, and ellipsis.
- Candidate ordering in `joust` is intentionally rule-heavy and order-sensitive. Reordering tie-breakers can change standard conformance, diagnostics, or GCC extensions for ambiguous calls.
- `maybe_warn_class_memaccess` intentionally reasons about class triviality, accessibility, deleted operations, raw memory builtins, and partial copies; false positives and missed warnings are likely if type-layout or builtin assumptions change.
- Reference lifetime extension rewrites expression trees and registers cleanups. Conditional-expression guards and recursive walks are especially sensitive because they must avoid destroying uninitialized temporaries while preserving constant-initialization behavior.
- `-Wdangling-reference` is heuristic: it assumes reference-returning functions may return reference parameters, but contains several suppressions for known false positives. `no_dangling` and reference-like class recognition directly affect warning quality.
- Function multiversion candidate ordering depends on target hooks and identical signature checks; target-specific behavior can change final overload selection.

## Unresolved Cross-Chunk References

- The definitions and invariants for `conversion`, conversion ranks/kinds, `z_candidate`, rejection reasons, `build_op_delete_call_1`, and candidate creation live earlier in `call.cc` outside this chunk.
- `implicit_conversion`, `reference_binding`, `direct_reference_binding`, `strip_standard_conversion`, and `build_user_type_conversion_1` are central to this chunk but implemented in the earlier chunk.
- The overload diagnostics called from this chunk (`print_z_candidate`, `print_z_candidates`, `implicit_conversion_error`, `maybe_emit_indirection_note`) are outside this line range.
- The final `#include "gt-cp-call.h"` depends on GCC gengtype output and marks this file as participating in GC root/table generation; the generated file is not visible in this chunk.
- Many semantic helpers used here are shared front-end APIs, not local to `call.cc`: template substitution, class layout/triviality, tree folding, cleanup registration, access control, constructor/destructor identifiers, ABI version checks, and target hooks need repository-wide context.

