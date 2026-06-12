# Chunk Research: chunk_c9f321f44c8e_0001

Source: `sources/gcc/gcc/cp/typeck.cc`  
Line range: 1-8283

## Scope

This chunk is the first and largest front section of GCC's C++ front-end expression type checker. It contains file setup, local forward declarations, type completion and compatibility utilities, common arithmetic and pointer type calculation, exception-spec comparison, layout compatibility checks, `sizeof`/`alignof` handling, lvalue-to-rvalue/array/function decay, member access construction, indirection and array subscripting, function-call argument conversion, most binary-operator construction, vector permutation wrappers, pointer arithmetic, address-of semantics, unary-operator construction, and the beginning of addressability marking.

The chunk ends mid-function inside `cxx_mark_addressable` at line 8283, so that function's complete behavior depends on the next chunk.

## APIs and Local Entry Points

Public or externally visible routines defined in this range include:

- Type completion and checking: `require_complete_type`, `complete_type`, `complete_type_or_maybe_complain`, `complete_type_or_else`.
- Common and merged type helpers: `cp_compare_floating_point_conversion_ranks`, `type_after_usual_arithmetic_conversions`, `composite_pointer_type`, `merge_types`, `strip_array_domain`, `common_type`, `common_pointer_type`.
- Exception and type comparison: `comp_except_specs`, `compatible_types_for_indirection_note_p`, `comptypes`, `same_type_ignoring_top_level_qualifiers_p`, `similar_type_p`, `next_common_initial_sequence`, `layout_compatible_type_p`, `at_least_as_qualified_p`, `comp_cv_qualification`, `comp_cv_qual_signature`, `compparms`.
- Size and alignment: `cxx_sizeof_or_alignof_type`, `cxx_sizeof_nowarn`, `cxx_sizeof_or_alignof_expr`, `cxx_alignas_expr`.
- Expression conversions: `invalid_nonstatic_memfn_p`, `is_bitfield_expr_with_lowered_type`, `unlowered_expr_type`, `decay_conversion`, `default_conversion`, `cp_perform_integral_promotions`, `perform_integral_promotions`, `string_conv_p`.
- Member access and lookup: `lookup_anon_field`, `build_class_member_access_expr`, `lookup_destructor`, `check_template_keyword`, `access_failure_info::{record_access_failure,get_any_accessor,add_fixit_hint,maybe_suggest_accessor}`, `finish_class_member_access_expr`, `build_simple_component_ref`, `build_ptrmemfunc_access_expr`.
- Operators and references: `build_dependent_operator_type`, `build_x_indirect_ref`, `build_indirect_ref`, `cp_build_fold_indirect_ref`, `cp_build_indirect_ref`, `cp_build_array_ref`, `build_array_ref`, `get_member_function_from_ptrfunc`, `build_function_call`, `build_function_call_vec`, `cp_build_function_call_nary`, `cp_comp_parm_types`, `cp_build_function_call_vec`, `build_x_binary_op`, `build_x_array_ref`, `build_omp_array_section`, `build_binary_op`, `cp_build_binary_op`, `build_x_vec_perm_expr`, `build_x_shufflevector`, `build_x_unary_op`, `cp_build_addressof`, `cp_truthvalue_conversion`, `contextual_conv_bool`, `condition_conversion`, `build_address`, `build_nop`, `cp_build_addr_expr`, `cp_build_unary_op`, `build_unary_op`, `genericize_compound_lvalue`, `unary_complex_lvalue`.
- The range begins `cxx_mark_addressable`, but only its opening cases are visible.

Static helpers defined here include `commonparms`, `original_type`, `merge_type_attributes_from`, `cp_common_type`, `composite_pointer_error`, `composite_pointer_type_r`, `comp_except_types`, `comp_array_types`, `comp_template_parms_position`, `cxx_safe_arg_type_equiv_p`, `cxx_safe_function_type_cast_p`, `structural_comptypes`, `cxx_sizeof_expr`, `cxx_alignof_expr`, `rationalize_conditional_expr`, `complain_about_unrecognized_member`, `op_unqualified_lookup`, `cp_strict_aliasing_warning`, `cp_build_indirect_ref_1`, `cp_build_function_call`, `error_args_num`, `convert_arguments`, `enum_cast_to_int`, `build_vec_cmp`, `warn_for_null_address`, `do_warn_enum_conversions`, `cp_pointer_int_sum`, `pointer_diff`, and `cp_build_addr_expr_1`.

Forward declarations at the top name several routines defined later outside this chunk: `pfn_from_ptrmemfunc`, `delta_from_ptrmemfunc`, `convert_for_assignment`, `get_delta_difference`, `casts_away_constness_r`, `casts_away_constness`, `maybe_warn_about_returning_address_of_local`, `is_std_move_p`, and `is_std_forward_p`.

## Control Flow

The early type-completion path is conservative: `require_complete_type` short-circuits templates and prior errors, then delegates to `complete_type_or_maybe_complain`. `complete_type` recursively completes array element types, lays out arrays when possible, lazy-loads module pending definitions for classes, and instantiates class template main variants. Failed completion flows through `note_failed_type_completion` and optional diagnostics.

Type unification is split into arithmetic, pointer, exception, and structural paths. Arithmetic conversions use `type_after_usual_arithmetic_conversions`, integral promotion, and `cp_common_type`; floating-point conversion rank comparison handles standard, extended, decimal, composite-mode, and bfloat cases. Pointer and pointer-to-member common types use `composite_pointer_type`, which handles null pointer constants, `void *`, Objective-C common types, noexcept function-pointer conversion, base-derived pointer conversions, pointer-to-member class conversions, then recursive cv-combination in `composite_pointer_type_r`.

`merge_types` assumes prior compatibility and recursively rebuilds pointer/reference, pointer-to-member, array, function, and method types while merging attributes, default arguments, memfn qualifiers/ref-qualifiers, exception specs, and late-return flags. `comptypes` chooses canonical-type equality when permitted, but falls back to `structural_comptypes` under structural equality, checking mode, non-strict comparisons, templates, typename resolution, aliases, function exception specs, template parameter positions, arrays, vectors, decltype/typeof/trait types, and pack-index types.

`layout_compatible_type_p` removes top-level cv, accepts exact same types, then checks standard-layout enums/classes. For enums it compares underlying types. For records it walks `next_common_initial_sequence`; for unions it compares unordered non-static field sets, including bitfield widths, `[[no_unique_address]]`, and field layout compatibility.

Size/alignment expression handling separates type operands from expression operands. Dependent or template-only operands produce syntactic `SIZEOF_EXPR`/`ALIGNOF_EXPR` nodes. Non-dependent operands are completed and routed to `c_sizeof_or_alignof_type`. Expression forms warn on array parameters, reject bitfields and unresolved overloads, respect GNU vs standard alignof semantics, and fold result expressions to `size_type_node`.

The conversion pipeline is layered. `decay_conversion` handles nondeduced contexts, nullptr constants, void misuse, invalid member-function expressions, function-to-pointer, array-to-pointer, bitfield declared-type restoration, rvalue marking, cv stripping from non-class rvalues, and complete-type checks. `cp_default_conversion` adds target-specific promotions and integral promotions before decay. `cp_perform_integral_promotions` has special bitfield logic so promoted bitfields use the declared bitfield type when required.

Member access first separates parser-level name resolution from expression construction. `finish_class_member_access_expr` handles dependent object/name/template/splice cases, Objective-C component references, class completeness, namespace/enum/class qualification, constructor/destructor spelling, base lookup, splice access, member template lookup, inaccessible-member suggestions, deprecation/unavailable warnings, and non-dependent template wrappers. It then calls `build_class_member_access_expr`, which validates the object class, marks member use, converts the object to the member's base, recurses through anonymous aggregates, computes field cv-qualification from object and field mutability, and constructs static member, field, member-function baselink, enumerator, or using-decl component forms.

Operator construction splits into `build_x_*` overload-aware wrappers and lower-level `cp_build_*` routines. The `build_x_*` entry points preserve dependent forms with saved phase-one operator lookups via `DEPENDENT_OPERATOR_TYPE`, try overloaded operators through `build_new_op`, then fall back to built-in semantics and create non-dependent template wrappers when needed.

`cp_build_binary_op` is the central built-in binary operator builder. It resolves nondeduced contexts, applies either decay or default conversions, strips type nops, handles overloaded functions by contextual instantiation, consults target invalid-op hooks, applies excess-precision conversions, warns about `NULL` arithmetic, handles scalar-to-vector conversion, then dispatches by operator. Special paths cover pointer subtraction and pointer plus/minus integer, division/modulo warnings and sanitizer instrumentation, bitwise shortening, logical vector operations, constant logical operand fix-its, shift warnings and sequencing, equality/relational pointer and pointer-to-member comparison, vector comparisons, three-way comparison rules and result category selection, enum arithmetic deprecation or C++26 errors, arithmetic common type calculation, sign/double-promotion warnings, complex-real arithmetic preserving signed zero semantics, short arithmetic optimizations, final conversions, UBSan/ASan instrumentation, overflow warnings, and `EXCESS_PRECISION_EXPR` wrapping.

Pointer arithmetic flows through `cp_pointer_int_sum` and `pointer_diff`. Pointer-integer addition completes the pointed-to type before delegating to c-family pointer arithmetic. Pointer subtraction requires complete, non-void, non-function, non-method object pointees, verifies pointer arithmetic context, may use wider integer arithmetic than `ptrdiff_t`, optionally emits ASan pointer-subtract calls, uses `POINTER_DIFF_EXPR` when possible, rejects incomplete and zero-sized aggregate pointees, divides by element size, then converts to `ptrdiff_t`.

Unary construction uses `build_x_unary_op` for overload-sensitive syntax and `cp_build_unary_op` for built-ins. Address-of has a dedicated path because default conversion would be wrong. `cp_build_addr_expr_1` handles overloaded functions, constructors/destructors, pointer-to-member-function formation constraints, `OFFSET_REF` pointer-to-member constants, reference conversions, `&*` cancellation, complex lvalue handling, bitfield rejection, static member function component refs, pointer-to-member-function wrapping, and location preservation. Built-in unary operations cover unary plus/minus, bit-not and complex conjugation, abs/conjugation, logical not, real/imag parts, pre/post inc/dec including complex lvalues, read-only checks, pointer increments on complete object types, Objective-C properties, volatile deprecation, enum increment/decrement permerrors, and bool increment/decrement restrictions.

## State and Data Mutations

This chunk heavily mutates GCC `tree` nodes and type metadata:

- `complete_type` propagates array element construction/destructor flags across all array type variants and may lay out array types.
- `merge_types` and pointer/common-type helpers synthesize type variants with merged target attributes and updated cv-qualification.
- `structural_comptypes` reads global comparison state such as `comparing_specializations`, `comparing_dependent_aliases`, `processing_template_decl`, `flag_checking`, and `param_use_canonical_types`.
- Expression builders set `TREE_READONLY`, `TREE_THIS_VOLATILE`, `TREE_SIDE_EFFECTS`, `TREE_CONSTANT`, `TREE_TYPE`, `TREE_OPERAND`, `PTRMEM_OK_P`, `COMPONENT_REF_SPLICE_P`, `CALL_EXPR_IFN`, and expression locations.
- `convert_arguments` edits the argument vector in place and may append default arguments.
- Template/dependent paths create minimum AST forms with saved original operands for later instantiation, often assigning synthetic dependent operator types.
- Warning suppression state is adjusted on generated expressions to avoid duplicate `-Waddress`, `-Wnonnull`, or strict-aliasing diagnostics.
- Some paths temporarily change global sanitizer state, e.g. suppressing instrumentation around pointer-to-member delta shifts in `get_member_function_from_ptrfunc`.

## Dependencies

This chunk relies on C++ front-end tree infrastructure from `cp-tree.h`, common C-family helpers, target hooks, sanitizer helpers, Objective-C++ hooks, and diagnostic machinery. Important dependency groups include:

- Type system and layout: `COMPLETE_TYPE_P`, `CLASS_TYPE_P`, `TYPE_MAIN_VARIANT`, `TYPE_CANONICAL`, `TYPE_DOMAIN`, `layout_type`, `build_cplus_array_type`, `cp_build_qualified_type`, `cp_build_type_attribute_variant`, `finish_underlying_type`, `std_layout_type_p`.
- Templates and dependent expressions: `processing_template_decl`, `dependent_type_p`, `type_dependent_expression_p`, `value_dependent_expression_p`, `instantiate_class_template`, `instantiate_non_dependent_expr`, `build_min_non_dep`, `build_min_nt_loc`, `comp_template_args`.
- Lookup and overloads: `lookup_member`, `lookup_base`, `lookup_name`, `build_new_op`, `lookup_template_function`, `lookup_and_finish_template_variable`, `build_baselink`, `mark_used`, `mark_single_function`.
- Conversions and initialization: `cp_convert`, `cp_convert_and_check`, `perform_implicit_conversion_flags`, `convert_for_initialization`, `convert_for_arg_passing`, `convert_default_arg`, `convert_arg_to_ellipsis`.
- Diagnostics: `error_at`, `permerror`, `pedwarn`, `warning_at`, `inform`, rich locations, fix-it helpers, `complain`/`tsubst_flags_t`.
- Sanitizers and warnings: `ubsan_instrument_division`, `ubsan_instrument_shift`, ASan pointer compare/subtract builtins, `strict_aliasing_warning`, `warn_for_div_by_zero`, sign/overflow/array/enum warnings.
- Objective-C++ interop: `objc_have_common_type`, `objc_common_type`, `objc_rewrite_function_call`, `objc_maybe_build_component_ref`, `objc_is_public`, `objc_is_property_ref`.
- Later-in-file helpers: pointer-to-member accessors, assignment conversion, constness analysis, return-local diagnostics, and std move/forward recognition are referenced but not defined in this chunk.

## Risks and Edge Cases

- `cp_build_binary_op` is a high-risk hub: small changes can affect arithmetic conversions, diagnostics, sanitizers, constant folding, C++20/26 behavior, vector extensions, and template instantiation simultaneously.
- Pointer-to-member function logic depends on target ABI state (`TARGET_PTRMEMFUNC_VBIT_LOCATION`, descriptor vtables) and constructs different equality/null tests depending on whether the virtual bit lives in `pfn` or `delta`.
- Template handling frequently returns syntactic/dependent trees before full semantic checks; moving diagnostics across these boundaries can break SFINAE or delayed-instantiation behavior.
- Type comparison mixes canonical fast paths with structural fallback. Canonical propagation bugs are detected only in checking builds, so changes here can produce silent miscompilations in release builds.
- Attribute merging is target-dependent and appears in common arithmetic, pointer composition, and type merging. Dropping or over-merging attributes can change ABI or aliasing behavior.
- `complete_type` can trigger module lazy loading and template instantiation as a side effect. Call placement matters for diagnostic timing and completeness.
- Array and conditional lvalue rewrites carefully preserve sequencing and avoid duplicating side effects; simplifications around `SAVE_EXPR`, `COMPOUND_EXPR`, and `COND_EXPR` risk behavior changes.
- `convert_arguments` mutates a `vec<tree>` that may be reallocated by appending defaults; callers such as `build_function_call_vec` assert when no such reallocation is expected.
- Several diagnostics are intentionally suppressed in macros, templates, unevaluated operands, or warning-disabled contexts. Reusing helpers without passing the right `complain` flags can cause noisy or missing diagnostics.
- The visible start of `cxx_mark_addressable` is incomplete in this chunk, so addressability behavior cannot be fully characterized without the next range.

## Unresolved Cross-Chunk References

- `cxx_mark_addressable` begins at line 8262 and continues beyond line 8283. The visible cases include `VIEW_CONVERT_EXPR`, `COMPONENT_REF`, `ADDR_EXPR`, `ARRAY_REF`, and `REALPART_EXPR`, but the function's full switch, failure behavior, and final return logic are outside this chunk.
- Top-level forward declarations for `pfn_from_ptrmemfunc` and `delta_from_ptrmemfunc` are used in pointer-to-member function call/equality code here, but their implementations are later in the file.
- `convert_for_assignment`, `get_delta_difference`, `casts_away_constness_r`, `casts_away_constness`, `maybe_warn_about_returning_address_of_local`, `is_std_move_p`, and `is_std_forward_p` are declared here but defined outside this chunk.
- `build_ptrmemfunc`, `build_ptrmemfunc_type`, and related pointer-to-member representation helpers are called here but are not fully defined in this range.
- Assignment, cast, return-expression, pointer target qualification, and constness code appears to live after this chunk and likely consumes several APIs defined here, especially conversion, lvalue, and address-taking helpers.
