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
