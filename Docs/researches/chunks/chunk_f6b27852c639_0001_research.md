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

