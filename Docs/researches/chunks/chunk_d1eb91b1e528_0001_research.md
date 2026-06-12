# Chunk Research: chunk_d1eb91b1e528_0001

Source path: `sources/gcc/gcc/c/c-typeck.cc`  
Line range: 1-8194

## Scope and Purpose

This chunk is the front half of GCC's C frontend expression type checker and expression builder. It defines global parser/context state for unevaluated contexts, implements C type compatibility/composite-type logic, default promotions and lvalue-to-rvalue conversion, member/array/indirect references, function-call argument conversion, unary/binary/conditional/comma/cast/assignment construction, atomic lvalue handling, Plan 9 anonymous-field pointer conversion support, and the first initializer diagnostic helpers.

The code operates almost entirely on GCC `tree` nodes and is shared by the C parser, C semantic actions, Objective-C hooks, OpenMP parsing, built-in function checking, sanitizer instrumentation, and later initializer code in this file.

## Public and Internal APIs in This Chunk

Externally visible C frontend helpers include:

- `null_pointer_constant_p`: implements C null pointer constant recognition, including integer zero, `void *` zero, and `nullptr_node`.
- `require_complete_type` and `c_incomplete_type_error`: enforce complete object types and emit detailed diagnostics for void, flexible array, unknown-bound array, and incomplete tagged/typedef types.
- `c_type_promotes_to`, `perform_integral_promotions`, `default_conversion`, `default_function_array_conversion`, `default_function_array_read_conversion`, and `convert_lvalue_to_rvalue`: implement default C promotions, array/function decay, read marking, constexpr initializer substitution, `_Atomic` loads, hardbool validation, and counted-by access wrapping.
- Type construction wrappers `c_build_pointer_type`, `c_build_pointer_type_for_mode`, `c_build_function_type`, `c_build_array_type`, `c_build_array_type_unspecified`, `c_build_type_attribute_qual_variant`, `c_build_type_attribute_variant`, and `c_reconstruct_complex_type`, which preserve C-specific variable-size/variably-modified bits.
- Type identity/compatibility APIs `c_type_canonical`, `c_type_tag`, `composite_type_internal`, `composite_type_cond`, `composite_type`, `common_type`, `comptypes`, `comptypes_same_p`, `comptypes_check_enum_int`, `comptypes_check_different_types`, `comptypes_equiv_p`, and `compatible_types_for_indirection_note_p`.
- Expression builders `lookup_field`, `build_component_ref`, `build_indirect_ref`, `build_array_ref`, `build_omp_array_section`, `build_external_ref`, `c_expr_sizeof_expr`, `c_expr_sizeof_type`, `c_expr_countof_expr`, `c_expr_countof_type`, `c_expr_maxof_type`, `c_expr_minof_type`, `build_function_call`, `build_function_call_vec`, `c_build_function_call_vec`, `parser_build_unary_op`, `parser_build_binary_op`, `build_unary_op`, `build_conditional_expr`, `build_compound_expr`, `build_c_cast`, `c_cast_expr`, and `build_modify_expr`.
- Usage/lvalue helpers `mark_exp_read`, `mark_decl_used`, `pop_maybe_used`, `save_maybe_used`, `restore_maybe_used`, `lvalue_p`, and `c_mark_addressable`.
- Counted-by and bounds-support API `handle_counted_by_for_component_ref`, plus internal helpers for `.ACCESS_WITH_SIZE`.

Important internal-only helpers in this chunk include `note_integer_operands`, `remove_c_maybe_const_expr`, `addr_space_superset`, `qualify_type`, `c_verify_type`, `c_set_type_bits`, `ptr_to_tagged_member`, `c_build_functype_attribute_variant`, `c_type_original`, `remove_qualifiers`, `transparent_union_replacement`, `comptypes_check_for_composite`, `comptypes_internal`, `comp_target_types`, `tagged_types_tu_compatible_p`, `function_types_compatible_p`, `type_lists_compatible_p`, `c_size_in_bytes`, `array_to_pointer_conversion`, `function_to_pointer_conversion`, `really_atomic_lvalue`, `maybe_get_constexpr_init`, `c_find_var_r`, `lookup_field_fuzzy*`, `should_suggest_deref_p`, `handle_counted_by_p`, `check_counted_by_attribute`, `build_counted_by_ref`, `build_access_with_size_for_counted_by`, `inform_declaration`, `comp_parm_types`, `convert_argument`, `convert_arguments`, `pointer_diff`, `build_atomic_assign`, `readonly_warning`, `lvalue_or_else`, `ep_convert_and_check`, `type_or_builtin_type`, `maybe_warn_nodiscard`, `handle_warn_cast_qual`, `c_safe_arg_type_equiv_p`, `c_safe_function_type_cast_p`, `find_anonymous_field_with_type`, `convert_to_anonymous_field`, and initializer diagnostic wrappers `error_init`, `pedwarn_permerror_init`, `pedwarn_init`, `permerror_init`, and the start of `warning_init`.

## Control Flow and Major Pipelines

Type construction and compatibility form the first major pipeline. C-specific builder wrappers create pointer/function/array/qualified variants and immediately propagate `C_TYPE_VARIABLE_SIZE` and `C_TYPE_VARIABLY_MODIFIED`. `comptypes_internal` recursively compares qualifiers, attributes, pointers, functions, arrays, vectors, and C23 compatible tagged types. The tagged-type path uses a stack-linked `tagged_tu_seen_cache` to avoid recursion loops, compares fields/enumerators, tracks enum-vs-int compatibility, different-but-compatible types, and warning-needed states in `comptypes_data`, and validates canonical aliasing assumptions through `comptypes_verify`.

Composite type creation flows through `composite_type_cond` into `composite_type_internal`. It handles pointer target composites, array domain selection and VLA conditional dimensions, C23 composite structs/unions with recursive cache protection, transparent union replacement, function return/argument merging, attribute merging, and qualified result construction. `common_type` and `c_common_type` separately implement usual arithmetic conversions for vectors, complex, decimal floating point, fixed point, `_BitInt`, real types, booleans, and enums.

Expression conversion starts with parser-provided `c_expr` values. Array/function expressions are decayed by `default_function_array_conversion`; read-producing conversions call `mark_exp_read`, optionally wrap counted-by fields with `.ACCESS_WITH_SIZE`, require complete types, replace C23 constexpr variable/member references with their initializer when allowed, emit generic atomic loads for `_Atomic` lvalues, remove value qualifiers after lvalue-to-rvalue conversion, and validate hardbool values by injecting a trap path for invalid representations.

Reference construction is layered. `build_external_ref` resolves identifiers, Objective-C ivars, implicit function declarations, deprecated/unavailable entities, enum constants, inline-static references, and usage/nonlocal context marking. `lookup_field` searches fields using a sorted field table when available, recursing through anonymous aggregates and Plan 9 typedef-name extension cases. `build_component_ref` validates Objective-C property/public access, incomplete aggregate types, member spelling suggestions, atomic aggregate member warnings, anonymous-field chains, field qualifiers/read-only/volatile flags, counted-by attribute legality, and unavailable/deprecated fields. `build_array_ref` normalizes `a[i]` vs `i[a]`, validates integer subscripts and vector subscripts, marks arrays addressable when needed, diagnoses C dialect/register/non-lvalue array cases, handles counted-by read wrapping, and either emits `ARRAY_REF` or lowers pointer indexing through `build_binary_op(PLUS_EXPR)` plus `build_indirect_ref`.

Function-call construction flows from `build_function_call` into vector form. `c_build_function_call_vec` resolves overloaded built-ins first, then `build_function_call_vec` validates callable pointer-to-function type, converts arguments, checks non-compatible casted function calls, checks built-in argument contracts, checks function-argument attributes, folds built-in calls when possible, emits ordinary calls otherwise, suppresses duplicate `nonnull` diagnostics, and wraps variably modified return types in `TARGET_EXPR`. `convert_arguments` performs arity diagnostics, deprecated non-prototype diagnostics, Objective-C selector argument renumbering, built-in prototype mismatch warnings, type-generic built-in special handling, excess precision removal/restoration, float default promotions, default integer promotions, null pointer constant detection, and delegates prototype conversions to `convert_argument`/`convert_for_assignment`.

Operator construction is split between parser wrappers and semantic builders. `parser_build_unary_op` and `parser_build_binary_op` preserve original operator/type metadata for diagnostics and call `build_unary_op`/`build_binary_op` respectively. `parser_build_binary_op` adds warnings for confusing precedence, logical operator misuse, tautological comparisons, `!` parentheses, string-literal comparisons, zero-as-null-pointer constants, array comparisons, enum comparisons, overflow, and `^` used as exponent notation. `build_unary_op` handles unary plus/minus, bit-not/conjugation, absolute operations, real/imag part, logical not, pre/post inc/dec, address-of, and parentheses; it performs lvalue checks, pointer arithmetic checks, Objective-C property increments, readonly diagnostics, atomic increment/decrement lowering, hardbool special cases, bit-field/reverse-storage-order address errors, `&*` cancellation, addressability marking, `offsetof` folding, integer-constant-expression tracking, and excess precision wrapping.

Assignments flow through `build_modify_expr`. It requires complete operands, rejects array assignment, enforces lvalue and readonly constraints, stabilizes compound-assignment LHS, preevaluates side-effecting RHS for compound assignments, builds the binary RHS for non-atomic compound assignment, handles Objective-C property setters and GC write barriers, adjusts actual bit-field storage types, warns for C++ enum compatibility, strips qualifiers, folds and converts through `convert_for_assignment`, lowers `_Atomic` assignments or compound assignments through `build_atomic_assign`, and converts the returned value back to the nominal LHS type when storage type differs.

Atomic expression handling has two paths. Reads in `convert_lvalue_to_rvalue` emit `__atomic_load` into a temporary and may optimize folded `tmp = __atomic_load_N(...)` into the `TARGET_EXPR` initializer. Writes and compound assignments in `build_atomic_assign` either emit generic `__atomic_store`, choose lock-free `__atomic_fetch_*`/`__atomic_*_fetch` built-ins for supported integer/pointer sizes, or synthesize a compare-exchange loop with optional floating-point environment save/clear/update calls for trapping math.

Conditional and comma expressions preserve C constant-expression bookkeeping. `build_conditional_expr` converts alternatives, handles excess precision semantic types, C++ enum compatibility warnings, zero-as-null-pointer diagnostics, arithmetic common type selection, void alternatives, pointer compatibility/address-space/void-pointer/Objective-C/nullptr cases, struct/union composite types, optional `flag_cond_mismatch`, branch conversion, vector-mask conditions, builtin-constant-p folding, duplicated branch warnings, and `C_MAYBE_CONST_EXPR` wrapping. `build_compound_expr` strips excess precision from the left operand, keeps the right operand's excess precision, diagnoses unused comma operands, warns on discarded nodiscard calls, and preserves integer-operand constant-expression metadata.

The chunk ends just after assignment support and just into initializer diagnostics. `find_anonymous_field_with_type` and `convert_to_anonymous_field` provide Plan 9 pointer-to-anonymous-field conversion support used by assignment conversion in later code. `error_init`, `pedwarn_init`, `permerror_init`, and `warning_init` are initializer-diagnostic helpers that depend on the spelling stack implemented later in the file.

## State and Invariants

Global parser/context state in this chunk includes `in_alignof`, `in_sizeof`, `in_countof`, `in_typeof`, `in_generic`, `c_in_omp_for`, `c_omp_array_section_p`, `c_last_sizeof_arg`, `c_last_sizeof_loc`, `found_missing_braces`, and requirement flags `require_constant_value`, `require_constant_elements`, and `require_constexpr_value`. These globals influence diagnostics, use marking, constant folding, and whether side effects in otherwise unevaluated contexts are considered real.

The maybe-used declaration stack `maybe_used_decls` records references encountered inside `sizeof`, `typeof`, `_Countof`, and `_Generic`. `mark_decl_used` defers such references through `record_maybe_used_decl`; `pop_maybe_used`, `save_maybe_used`, and `restore_maybe_used` either discard or promote them depending on whether the unevaluated construct actually evaluates a VLA/VM/generic-selected operand.

Type invariants are checked by `c_verify_type`: pointer/function/array derived types must have VM and structural-equality bits consistent with their target/element/return types, pointer/function types cannot be variable-size, and arrays with non-constant bounds or variable-sized elements must carry both variable-size and variably-modified flags. Most C type builders in this chunk call `c_set_type_bits` to preserve these invariants.

Compatibility state is accumulated in `comptypes_data`: `enum_and_int_p`, `different_types_p`, and `warning_needed` are outputs; `anon_field` and `pointedto` are recursion context; `equiv` and `ignore_promoting_args` alter comparison semantics; `cache` prevents recursion on tagged types.

Expression trees carry side-effect and diagnostic state through `TREE_SIDE_EFFECTS`, `TREE_READONLY`, `TREE_THIS_VOLATILE`, `TREE_ADDRESSABLE`, `DECL_READ_P`, `C_DECL_USED`, `DECL_NONLOCAL`, `C_FUNC_NONLOCAL_CONTEXT`, `C_MAYBE_CONST_EXPR_*`, `TREE_OVERFLOW`, and source locations/ranges. Many builders intentionally use `protected_set_expr_location` or `SET_EXPR_LOCATION` so diagnostics downstream remain tied to the operator token or expression operand.

## Dependencies

This chunk depends on core GCC tree infrastructure and C frontend declarations from `c-tree.h`, generic folding/conversion helpers, diagnostics, attributes, builtins, target hooks, Objective-C hooks, OpenMP state, sanitizers, transaction memory, and parser obstacks.

Prominent cross-file dependencies include:

- Type/tree construction and inspection: `build_*`, `fold_build*`, `convert`, `TREE_CODE`, `TYPE_*`, `DECL_*`, `COMPOUND_LITERAL_EXPR_DECL`, `TREE_TYPE`, `TYPE_MAIN_VARIANT`, `TYPE_CANONICAL`, `SET_TYPE_STRUCTURAL_EQUALITY`.
- C frontend helpers outside this chunk/file section: `c_build_qualified_type`, `c_type_variably_modified_p`, `c_type_unspecified_p`, `c_promoting_integer_type_p`, `c_common_fixed_point_type_for_size`, `c_common_unsigned_type`, `c_common_type_for_size`, `c_fully_fold`, `c_wrap_maybe_const`, `c_objc_common_truthvalue_conversion`-adjacent truth handling, `groktypename`, `c_sizeof`, `c_countof_type`, `c_maxof_type`, `c_minof_type`.
- Diagnostics and warnings: `error_at`, `warning_at`, `pedwarn`, `pedwarn_c11`, `pedwarn_c23`, `permerror_opt`, `emit_diagnostic`, `auto_diagnostic_group`, `gcc_rich_location`, `rich_location`, fix-it helpers, `inform`, and warning option globals.
- Builtin/call checking: `resolve_overloaded_builtin`, `check_builtin_function_arguments`, `check_function_arguments`, `builtin_decl_explicit`, `builtin_decl_implicit`, `fndecl_built_in_p`, `reject_gcc_builtin`, `targetm.calls.invalid_arg_for_unprototyped_fn`.
- Objective-C integration: `objc_is_public`, `objc_maybe_build_component_ref`, `objc_lookup_ivar`, `objc_rewrite_function_call`, `objc_message_selector`, `objc_have_common_type`, `objc_common_type`, `objc_is_property_ref`, `objc_build_incr_expr_for_property_ref`, `objc_maybe_build_modify_expr`, `objc_generate_write_barrier`.
- OpenMP and sanitizer integration: `OMP_ARRAY_SECTION`, `c_omp_array_section_p`, `sanitize_flags_p`, `BUILT_IN_ASAN_POINTER_SUBTRACT`.
- Atomic lowering: `BUILT_IN_ATOMIC_LOAD`, `BUILT_IN_ATOMIC_STORE`, fetch/add/sub/and/or/xor builtins, `BUILT_IN_ATOMIC_COMPARE_EXCHANGE`, `targetm.atomic_assign_expand_fenv`, memory model constants.
- Counted-by support: `c_flexible_array_member_type_p`, `IFN_ACCESS_WITH_SIZE`, `is_access_with_size_p`, and attribute lookup.

## Risks and Edge Cases

The highest-risk areas are compatibility and composite type recursion. C23 compatibility for distinct tagged types builds new composite aggregate nodes, copies fields, handles bit-fields, calls `finish_struct`, and uses stack caches to avoid recursion; mistakes here can affect both source compatibility and middle-end aliasing through `TYPE_CANONICAL`.

Address-space qualifier merging is subtle. `addr_space_superset`, `qualify_type`, `common_pointer_type`, `comp_target_types`, pointer subtraction, conditional expressions, and casts all rely on target hooks for named address-space subset relations. Incorrect merging can silently permit invalid pointer operations or reject target-specific valid ones.

`C_MAYBE_CONST_EXPR` and `EXCESS_PRECISION_EXPR` propagation appears throughout unary, conditional, comma, cast, assignment, argument conversion, `sizeof`, and `_Countof`. Misplacing these wrappers can change constant-expression validity, folding behavior, overflow diagnostics, or whether unevaluated integer operands remain permitted.

Atomic lowering is complex and side-effect sensitive. The code must preserve correct read marking, memory order, result value for pre/post operations, addressability of temporaries, floating-point exception behavior, and fallback from lock-free builtins to CAS loops. It also interacts with warning code that treats artificial temporaries specially.

The counted-by `.ACCESS_WITH_SIZE` integration is context-dependent. It is intentionally skipped in `offsetof`, `typeof`, and `alignof`, generated only for reads, and has separate behavior for flexible array members and pointer fields. The code must not turn unevaluated or address-taking contexts into runtime access instrumentation.

Function-call conversion has many dialect/builtin exceptions: builtins declared without prototypes, type-generic builtins, Objective-C selectors, deprecated non-prototype calls in C23, excess precision, default promotions, null pointer constants, and hidden atomic builtin arguments. Arity and type diagnostics depend on keeping `arg_loc`, `origtypes`, `parmnum`, and `argnum` aligned.

Reference builders modify addressability and lvalue/read state. `build_array_ref` can clear register allocation by overriding register array addressability for valid array references, while `c_mark_addressable` rejects true address-taking of register variables and bit-fields. These paths must preserve the difference between array indexing requirements and explicit `&`.

Diagnostics are tightly coupled to source locations and macro expansion handling. Many functions deliberately use expansion-point locations, rich locations, fix-its, or declaration notes. Refactors that lose `component_loc`, `arrow_loc`, `arg_loc`, or original operand types would degrade diagnostics or change warning suppression.

## Unresolved Cross-Chunk References

Several important callees are declared in this chunk but implemented later in `c-typeck.cc`, outside line 8194: `convert_for_assignment`, `valid_compound_expr_initializer`, spelling-stack helpers `push_string`, `push_member_name`, `spelling_length`, `print_spelling`, initializer processing `digest_init`, `output_init_element`, `output_pending_init_elements`, designator/range/pending-init helpers, `set_nonincremental_init*`, and `find_init_member`.

`build_binary_op` is heavily used in this chunk but its definition is outside the requested range. Correct interpretation of `parser_build_binary_op`, pointer arithmetic, compound assignment RHS construction, atomic CAS-loop RHS construction, `build_array_ref`, and conditional/vector truth handling depends on that later implementation.

Initializer diagnostic helpers at lines 8106-8194 depend on spelling-stack state and functions whose definitions begin later. The chunk shows how diagnostics will be emitted and annotated, but not how initializer component spellings are pushed/popped.

Many helper functions and globals come from other GCC frontend or middle-end files, including type layout/folding, Objective-C semantics, OpenMP handling, built-in validation, warning helpers, hardbool attributes, counted-by predicates, sanitizer instrumentation, and target hooks. Their contracts are inferred from call sites here but not proven within this chunk.

`build_modify_expr` calls `convert_for_assignment`, which is one of the central assignment-conversion and diagnostic routines but is later in the same source file. As a result, this chunk shows assignment orchestration and final lowering, but not the detailed compatibility diagnostics for scalar/pointer/aggregate assignment conversions.

