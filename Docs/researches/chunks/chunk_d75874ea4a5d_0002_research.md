# Chunk Research: chunk_d75874ea4a5d_0002

Source path: `sources/gcc/gcc/cp/typeck.cc`
Line range: 8284-12463

## Scope

This chunk covers the latter half of GCC C++ front-end type checking support in `typeck.cc`. It starts inside the tail of `cxx_mark_addressable`, then defines expression builders for conditional, comma, cast, assignment, pointer-to-member, initialization, return-statement, pointer-qualification, cv-qualification, lvalue, user-defined literal, and implicit-declaration handling. The range ends at the end of the file with `c_decl_implicit`.

The code is mostly front-end tree construction and validation. It translates C++ semantic rules into GCC `tree` nodes, emits diagnostics under `tsubst_flags_t complain`, preserves template-dependent syntax where necessary, and mutates selected compiler state such as return-value tracking and addressability flags.

## APIs

- `cxx_mark_addressable()` tail marks declarations, constructors, target temporaries, and functions as addressable, rejects taking the address of `this`, warns for register variables, and recursively marks anonymous-union value expressions or target slots.
- Conditional and comma-expression builders are `build_x_conditional_expr()`, `build_x_compound_expr_from_list()`, `build_x_compound_expr_from_vec()`, `build_x_compound_expr()`, `build_compound_expr()`, and `cp_build_compound_expr()`. They handle template dependence, overloaded comma lookup, GNU omitted middle operand support, excess precision wrappers, target-expression optimization, and diagnostics for expression lists treated as comma expressions.
- Cast APIs and helpers include `build_static_cast()`, `build_reinterpret_cast()`, `build_const_cast()`, `build_c_cast()` overloads, `cp_build_c_cast()`, and private workers `build_static_cast_1()`, `build_reinterpret_cast_1()`, `build_const_cast_1()`, `build_nop_reinterpret()`, `check_for_casting_away_constness()`, `maybe_warn_about_useless_cast()`, and `maybe_warn_about_cast_ignoring_quals()`.
- Pointer-to-member conversion APIs are `convert_ptrmem()`, `convert_member_func_to_ptr()`, `get_delta_difference_1()`, `get_delta_difference()`, `build_ptrmemfunc1()`, `build_ptrmemfunc()`, `expand_ptrmemfunc_cst()`, `pfn_from_ptrmemfunc()`, and `delta_from_ptrmemfunc()`. They encode data-member offsets, member-function `{pfn, delta}` constructors, virtual-function vtable offsets, null pointer-to-member constants, and base-class delta adjustment.
- Assignment and modification APIs are `maybe_warn_self_move()`, c-common `build_modify_expr()`, `cp_build_modify_expr()`, and `build_x_modify_expr()`. They handle plain assignment, initialization, compound assignment, overloaded operators, conditional lvalues, min/max lvalues, array initialization/assignment, Objective-C write barriers, and template-dependent `MODOP_EXPR` preservation.
- Conversion APIs `convert_for_assignment()` and `convert_for_initialization()` centralize implicit conversion for assignments, argument passing, default arguments, initialization, returns, and reference initialization. They emit rich type-mismatch diagnostics and delegate to overload/conversion machinery.
- Return/move helpers are `maybe_warn_about_returning_address_of_local()`, `decl_in_std_namespace_p()`, `is_std_forward_p()`, `is_std_move_p()`, `can_do_nrvo_p()`, `want_nrvo_p()`, `can_elide_copy_prvalue_p()`, `treat_lvalue_as_rvalue_p()`, `maybe_warn_pessimizing_move()`, and `check_return_expr()`.
- Pointer and cv-qualification helpers are `comp_ptr_ttypes_real()`, `comp_ptr_ttypes()`, `error_type_p()`, `ptr_reasonably_similar()`, `comp_ptr_ttypes_const()`, `cp_type_quals()`, `type_memfn_rqual()`, `type_memfn_quals()`, `apply_memfn_quals()`, `cv_qualified_p()`, `cp_has_mutable_p()`, `cp_apply_type_quals_to_decl()`, `casts_away_constness_r()`, `casts_away_constness()`, and `non_reference()`.
- Final utility APIs are `lvalue_or_else()`, `check_raw_literal_operator()`, `check_literal_operator_args()`, and `c_decl_implicit()`.

## Control Flow

`build_x_conditional_expr()` and `build_x_compound_expr()` first preserve dependent template syntax with minimal tree nodes. For non-dependent operands, they delegate to semantic builders and, during template processing, wrap non-dependent results back into template-preserving nodes with original operands.

`cp_build_compound_expr()` converts the left operand to `void`, unwraps `EXCESS_PRECISION_EXPR`, and if the right operand is a `TARGET_EXPR`, injects the comma operation into the target initializer to avoid extra temporaries. Otherwise it resolves nondeduced context, rejects unknown overload sets without context, and returns a `COMPOUND_EXPR`.

Cast construction follows the C++ cast hierarchy. `build_static_cast_1()` tries downcast-to-reference, rvalue-reference binding, cast-to-void, abstract-class rejection, direct initialization, C++20 aggregate/array first-element initialization, inverse standard conversions, class pointer downcasts, pointer-to-member conversions, and `void*` to object-pointer casts. `build_reinterpret_cast_1()` handles reference reinterpretation via address and recursive pointer cast, pointer/member-function extension casts, decay conversion, pointer-integral casts, pointer/function/member-pointer reinterpretation, alignment and aliasing warnings, vector/scalar cases, and invalid-cast diagnostics. `build_const_cast_1()` restricts casts to pointers, references, or pointer-to-data-members, rejects function targets, converts reference casts through pointer forms, and uses `comp_ptr_ttypes_const()` to verify similarity.

`cp_build_c_cast()` implements the C-style cast sequence: preserve Objective-C object pointer casts, special-case array and function target types, warn for integer-to-pointer size changes, try `const_cast`, then `static_cast`, then `reinterpret_cast`, and finally apply a follow-on `const_cast` if the successful cast differs only by cv-qualification.

`cp_build_modify_expr()` is a large state machine for assignment-like operations. It strips leading comma expressions on the left, rewrites preincrement/predecrement and nested modify expressions through `genericize_compound_lvalue()`, lowers `MIN_EXPR`/`MAX_EXPR` lvalue assignments into conditional assignments, stabilizes RHS evaluation for conditional and compound assignments, calls overloaded assignment when appropriate, rejects non-lvalues and readonly destinations, handles arrays through initializer digestion or `build_vec_init()`, then emits `MODIFY_EXPR` or `INIT_EXPR` with side effects.

Pointer-to-member conversion computes base deltas with `lookup_base()`. Valid direct base conversions return `BINFO_OFFSET`; inverse conversions negate the offset; virtual-base conversions produce diagnostics. Member-function pointer construction either adjusts an existing pointer-to-member-function object, builds a null `{0, converted-null-pfn}`, instantiates unknown overloads, or creates a `PTRMEM_CST`. Virtual member functions encode a vtable byte offset plus the target ABI's virtual-bit convention.

`convert_for_assignment()` validates implicit convertibility with `can_convert_arg_bad()`, reports context-specific diagnostics by `impl_conv_rhs`, optionally instantiates unresolved overloaded functions for better errors, suggests format attributes, warns for boolean assignment and packed members, then calls `perform_implicit_conversion_flags()`. `convert_for_initialization()` preserves reference initialization through `initialize_reference()`, completes destination types, bypasses copy-initialization for direct-init expressions, and otherwise reuses assignment conversion for non-class types.

`check_return_expr()` handles constructor/destructor returns, template-dependent returns, `auto` return deduction, missing or extra return values, `operator new` returning null, Effective C++ assignment-operator warnings, NRVO candidate tracking, pessimizing/redundant `std::move` warnings, implicit move from local return expressions, return conversion, dangling local-address warnings, consteval-use checks, final result initialization, NRVO marking, and return-value sentinel insertion.

Pointer qualification comparison loops descend through pointer, pointer-to-member, and array levels. They compare tree codes, pointer-to-member base types, cv-qualification signatures, vector target compatibility, array bounds policy, and final pointee similarity.

## State and Invariants

- Most functions operate on GCC `tree` nodes and assume valid `TREE_TYPE`, `TREE_CODE`, operand layout, and language-specific macros for C++ entities. Error propagation is consistently represented by `error_mark_node`.
- Diagnostics are gated by `tsubst_flags_t complain`, warning options such as `warn_useless_cast`, `warn_ignored_qualifiers`, `warn_cast_qual`, `warn_self_move`, `warn_pessimizing_move`, `warn_redundant_move`, `warn_dangling_reference`, and language dialect gates such as `cxx11`, `cxx20`, `cxx23`, and `cxx26`.
- Template mode uses `processing_template_decl`, `dependent_type_p()`, and `type_dependent_expression_p()` to preserve source-level forms instead of prematurely diagnosing or lowering expressions.
- Cast functions record destination types with `used_types_insert()` and sometimes intentionally keep `NOP_EXPR` or `REINTERPRET_CAST_P` markers so later constexpr and value-category logic can still observe explicit casts.
- Assignment building mutates side-effect flags, warning suppression, preevaluation `COMPOUND_EXPR`s, Objective-C barriers, and `TARGET_EXPR` elision state.
- Pointer-to-member-function state is ABI-sensitive: `{pfn, delta}` fields, `TARGET_PTRMEMFUNC_VBIT_LOCATION`, `ptrmemfunc_vbit_in_pfn`, `ptrmemfunc_vbit_in_delta`, vtable entry size, and class base offsets must remain mutually consistent.
- Return checking mutates function-level state: `current_function_returns_value`, `current_function_returns_null`, `current_function_return_value`, `TREE_NO_WARNING` via `*no_warning`, dangling return status via `*dangling`, NRVO markers with `INIT_EXPR_NRV_P`, warning suppression on `current_function_decl`, and deduced return type through `apply_deduced_return_type()`.
- Type-qualification helpers assert that method and reference types do not carry ordinary const/volatile quals directly, and that function cv/ref qualifiers are read through the appropriate function-type or `this` parameter representation.

## Dependencies

- The chunk depends on core GCC tree infrastructure: `tree`, `location_t`, `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `build1`, `build2`, `build3`, `fold_build*`, `build_nop`, `fold_convert`, `CONSTRUCTOR`, `TARGET_EXPR`, `CALL_EXPR`, `COMPOUND_EXPR`, `COND_EXPR`, and declaration flags.
- C++ front-end semantic helpers used heavily here include overload resolution, conversion, and initialization helpers such as `build_conditional_expr()`, `build_new_op()`, `perform_direct_initialization_if_possible()`, `perform_implicit_conversion_flags()`, `can_convert()`, `can_convert_arg_bad()`, `initialize_reference()`, `build_special_member_call()`, `convert_from_reference()`, `decay_conversion()`, `ocp_convert()`, `cp_convert()`, `cp_convert_and_check()`, and `digest_init()`.
- Class hierarchy and pointer-to-member logic depends on `lookup_base()`, `BINFO_OFFSET`, `BINFO_TYPE`, `DERIVED_FROM_P`, `same_or_base_type_p()`, `build_base_path()`, `binfo_from_vbase()`, `binfo_or_else()`, `build_ptrmem_type()`, `build_ptrmemfunc_type()`, `make_ptrmem_cst()`, and `TYPE_PTRMEM*` macros.
- Diagnostics depend on `error_at()`, `warning_at()`, `permerror()`, `pedwarn()`, `inform()`, `auto_diagnostic_group`, `gcc_rich_location`, and option identifiers such as `OPT_Wcast_qual`, `OPT_Wuseless_cast`, `OPT_Wignored_qualifiers`, `OPT_Wreturn_local_addr`, `OPT_Wnrvo`, and `OPT_Wredundant_move`.
- Return and move logic depends on current front-end context globals including `current_function_decl`, `current_class_ptr`, `current_class_ref`, `current_binding_level`, `in_function_try_handler`, `cfun`, and target hooks such as `targetm.cxx.cdtor_returns_this()`.
- Sanitizer and runtime checks use `sanitize_flags_p()`, `cp_ubsan_maybe_instrument_downcast()`, `ubsan_maybe_instrument_reference()`, and `check_out_of_consteval_use()`.
- Objective-C integration points are `c_dialect_objc()`, `objc_is_object_ptr()`, `objc_compare_types()`, `objc_maybe_build_modify_expr()`, `objc_generate_write_barrier()`, and `objc_message_selector()`.

## Risks

- The chunk starts in the middle of `cxx_mark_addressable()`, so the initial loop cases and function comment must be read from the previous chunk to understand all addressability paths.
- Cast handling is order-sensitive. Reordering `const_cast`, `static_cast`, and `reinterpret_cast` attempts in `cp_build_c_cast()` would change C-style cast semantics and diagnostics.
- Many cast paths intentionally suppress or downgrade diagnostics when called as part of a C-style cast. Confusing `c_cast_p` with an explicit named cast can either reject valid C-style casts or silently allow invalid named casts.
- Pointer-to-member conversion is subtle around virtual bases, inverse conversions, null encodings, and target ABI virtual-bit placement. Small representation changes can break constant initialization, runtime calls, or template argument validity.
- Assignment to conditional expressions and compound lvalues relies on RHS stabilization to preserve sequencing. Missing a `stabilize_expr()` or `unshare_expr()` path can duplicate side effects or share sanitizer-generated `SAVE_EXPR`s across branches.
- Return checking combines diagnostics, conversion, NRVO, implicit move, coroutine ramp behavior, lambda thunk behavior, and auto return deduction. Changes in one part can affect user-visible warnings, copy elision, or generated return initialization.
- Warning helpers identify `std::move` and `std::forward` by namespace/name/call shape after lowering. Alternative standard-library implementations, inline namespaces, or changed lowering forms can create false negatives or false positives.
- Pointer qualification comparison deliberately handles arrays, function types, pointer-to-member base classes, opaque vector pointers, and error types specially. Simplifying these loops risks regressions in C++ qualification conversions and diagnostic recovery.
- Several functions rely on `gcc_assert` for invariants that may be reachable only after earlier semantic filtering. Calling them from new paths without the same preconditions can turn bad user code into internal compiler errors.

## Unresolved Cross-Chunk References

- Lines before 8284 contain the beginning of `cxx_mark_addressable()` and the preceding unary/lvalue helper code that leads into this chunk.
- Most helper implementations called by this chunk are outside the line range, including overload resolution, initialization, reference binding, class hierarchy lookup, sanitizer instrumentation, Objective-C support, and lower-level tree builders.
- The `typeck.cc` file ends at line 12463, so there is no following source chunk for this file, but declarations in headers and earlier chunks determine the visibility and external callers of the APIs listed here.
- Return-checking behavior depends on `finish_function()`, `finalize_nrv`, coroutine lowering, and tree CFG handling outside this chunk.
- Pointer-to-member ABI behavior depends on target configuration and type layout definitions outside this source file.
