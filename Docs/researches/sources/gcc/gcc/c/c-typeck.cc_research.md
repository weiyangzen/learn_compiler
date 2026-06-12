# Research: sources/gcc/gcc/c/c-typeck.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d1eb91b1e528_0001: lines 1-8194
- chunk_3fb8fcfdce7e_0002: lines 8195-16416
- chunk_2db3922f3657_0003: lines 16417-19045

## Synthesized Findings

### chunk_d1eb91b1e528_0001 lines 1-8194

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



### chunk_3fb8fcfdce7e_0002 lines 8195-16416

# Chunk Research: chunk_3fb8fcfdce7e_0002

Source path: `sources/gcc/gcc/c/c-typeck.cc`
Line range: 8195-16416

## Scope

This chunk covers C type checking after initializer diagnostics begin: assignment and initializer conversion, braced initializer state machines, inline asm validation, statement builders, return/switch/break/continue handling, expression statement and statement-expression construction, binary operator typing/folding/diagnostics, truth-value conversion, and the beginning of OpenMP/OpenACC construct and array-section handling. The chunk ends inside `handle_omp_array_sections`, so the final map-clause expansion result is outside this chunk.

## APIs

- `maybe_warn_string_init` warns for parenthesized string constants used to initialize arrays under pedantic mode.
- `get_fndecl_argument_location`, `inform_for_arg`, `pp_element_quoted_decl`, and `maybe_inform_typedef_location` support richer diagnostics for mismatched function arguments and incompatible pointer typedefs.
- `convert_for_assignment` is the central C conversion checker for assignment-like contexts: argument passing, assignment, initialization, const initialization, and return. It validates void values, references, vectors, arithmetic conversions, pointer conversions, qualifiers, scalar storage order, Objective-C compatibility, enum compatibility, integer-pointer conversions, `nullptr_t`, and final incompatible-type errors before returning a converted tree or `error_mark_node`.
- `valid_compound_expr_initializer`, `store_init_value`, `constexpr_init_fits_real_type`, `check_constexpr_init`, and `digest_init` perform non-braced initializer validation, constant-expression enforcement, C23 `constexpr` checks, string/array handling, vector constant conversion, compound literal/static initializer handling, and scalar conversion through `convert_for_assignment`.
- Spelling helpers `push_string`, `push_member_name`, `push_array_bounds`, `spelling_length`, and `print_spelling` maintain human-readable initializer paths such as `obj.field[3]` for diagnostics.
- Initializer APIs `start_init`, `finish_init`, `really_start_incremental_init`, `finish_implicit_inits`, `push_init_level`, `pop_init_level`, `set_init_index`, `set_init_label`, `process_init_element`, and `c_maybe_optimize_large_byte_initializer` manage braced aggregate initialization, designators, ranges, missing-brace diagnostics, and raw byte initializer optimization.
- Pending-initializer helpers `init_node_successor`, `add_pending_init`, `set_nonincremental_init`, `set_nonincremental_init_from_string`, `find_init_member`, `output_init_element`, `init_field_decl_cmp`, and `output_pending_init_elements` store out-of-order designator initializers in an AVL tree and eventually emit ordered `constructor_elt` vectors.
- `build_asm_stmt` and `build_asm_expr` validate GNU asm operands, constraints, addressability, constantness outside functions, register-use restrictions, and build `ASM_EXPR`.
- Statement APIs `c_finish_goto_label`, `c_finish_goto_ptr`, `c_finish_return`, `c_start_switch`, `do_case`, `c_finish_switch`, `c_finish_if_stmt`, `c_finish_bc_stmt`, `c_process_expr_stmt`, `c_finish_expr_stmt`, `c_begin_stmt_expr`, `c_finish_stmt_expr`, `c_begin_compound_stmt`, `c_end_compound_stmt`, and `push_cleanup` build C front-end statement trees and issue statement-level diagnostics.
- `build_vec_cmp`, `maybe_warn_for_null_address`, and `build_binary_op` implement binary operator typing, warnings, sanitizer instrumentation, vector comparison lowering, pointer arithmetic/comparison rules, shift/division checks, integer-constant-expression tracking, and excess-precision wrapping.
- `c_objc_common_truthvalue_conversion` validates scalar truth conversion and preserves integer constant-expression metadata where required.
- `c_expr_to_decl` unwraps compound literals to their backing decls while reporting possible side effects for automatic compound literals.
- `c_finish_omp_construct`, `c_finish_oacc_data`, `c_finish_oacc_host_data`, `c_begin_omp_parallel`, `c_finish_omp_parallel`, `c_begin_omp_task`, `c_finish_omp_task`, `c_finish_omp_cancel`, `c_finish_omp_cancellation_point`, `handle_omp_array_sections_1`, and the visible start of `handle_omp_array_sections` build OpenMP/OpenACC statement nodes and validate array-section clauses.

## Control Flow

- `convert_for_assignment` first normalizes diagnostics locations and Objective-C argument naming, then strips `EXCESS_PRECISION_EXPR`, checks identical main variants, rejects void and incomplete RHS values, handles reference parameters by taking addresses and recursively converting as pointers, and then branches by destination/source type classes. Pointer cases dominate the middle of the function: address-space and scalar-storage-order checks run before qualifier/sign/incompatible-pointer diagnostics, typedef notes, packed-member warnings, and final `convert`.
- `digest_init` folds initializers unless parsing an OpenMP `for`, tracks whether the original expression remains an integer or arithmetic constant expression, then takes specialized paths for character arrays from string constants, constant vector constructors, compatible same-type initializers, scalar conversions, and invalid aggregate/VLA cases.
- `store_init_value` computes null-pointer and constant-expression flags from the raw initializer, calls `digest_init`, writes `DECL_INITIAL`, warns for traditional automatic aggregate initialization, checks static initializer overflow warnings, and fixes incomplete array type domains from compound literal sizes.
- Braced initialization starts with `start_init`, which snapshots the outer initializer globals into `initializer_stack`, resets constructor/spelling stacks, and sets constant/constexpr requirements. `finish_init` releases active constructor stack nodes, asserts no dangling range stack, restores the outer initializer globals, and frees the spelling buffer.
- `really_start_incremental_init` initializes top-level constructor state by type class: records/unions start at `TYPE_FIELDS`, arrays derive `constructor_index` and `constructor_max_index` from the domain, GNU vectors become fixed-size array-like initializers, and scalars are represented by `constructor_fields = constructor_type` with `constructor_braced_scalar = true`.
- `push_init_level` saves current constructor globals, optionally finds an already-initialized subobject for implicit braces, descends into the selected record field or array element, records missing-brace fix-it state for implicit level 1, restores a previous `CONSTRUCTOR` value when reentering a designator target, and initializes child record/array/vector/scalar traversal state.
- `pop_init_level` closes implicit child levels first for explicit braces, flushes pending AVL nodes, diagnoses flexible array member initialization and missing field/braces cases, returns either a replacement scalar expression, `error_mark_node`, or a built `CONSTRUCTOR`, then restores the parent constructor state and spelling depth.
- Designator flow is shared by `set_designator`, `set_init_index`, and `set_init_label`: the first designator pops implicit levels back to the closest explicit braces, deeper designators push implicit sublevels, array indices/ranges are folded and bounds checked, field names use `lookup_field` plus fuzzy suggestions, and range designators populate `constructor_range_stack`.
- `process_init_element` is the main braced initializer driver. It handles superfluous string braces, exhausted implicit levels, range designator `save_expr`, record/union/array/vector/scalar dispatch, subaggregate descent via `initialize_elementwise_p`, raw byte splitting via `maybe_split_raw_data`, flexible array errors, excess element warnings, and replays range designators until complete.
- `add_pending_init` inserts or replaces pending array/field initializers in an AVL tree. Array `RAW_DATA_CST` values get special overlap handling: old byte ranges can be split, shrunk, or converted into scalar byte nodes, and override warnings are suppressed for implicit merges.
- `output_init_element` folds and validates each element, invokes `digest_init`, enforces constant/static and constexpr requirements, warns on enum bit-field C++ compatibility, ignores zero-sized fields without side effects, routes out-of-order elements into the pending tree, handles union overrides, pushes ordered constructor elements, and advances unfilled field/index state.
- `build_asm_expr` first resolves named operands, validates all outputs and stores their constraints for input matching, then validates inputs. It handles memory-only addressability, lvalue-to-rvalue conversion, void expression rejection, register constraints outside functions, special `:` constraint address requirements, side effects and constantness at file scope, and `-` modifier placement before building `ASM_EXPR`.
- `c_finish_return` folds the returned value, diagnoses mismatches with void/non-void functions, converts through `convert_for_assignment`, converts to `DECL_RESULT` type with late binary-op semantics where needed, warns for returning addresses of local labels, nested functions, or local variables, builds a `MODIFY_EXPR` into the result decl, and wraps it in `RETURN_EXPR`.
- Switch handling pushes a `c_switch` node with a splay-tree of cases, original condition type, binding snapshot, and boolean-condition flag. Case labels fold non-constant expressions for pedantic diagnostics, validate switch context and jump warnings, then call `c_add_case_label`. Finish-time emits switch warnings, all-cases/no-break flags, deletes the splay tree, releases bindings, and pops the stack.
- `c_finish_stmt_expr` ends the compound statement, finds the last non-debug statement through nested statement lists and cleanup wrappers, emits unused-value warnings for preceding statements, returns a simple expression directly when no bindings are present, or rewrites the last expression into a temporary assignment wrapped by `TARGET_EXPR`.
- `build_binary_op` dispatches by `tree_code`, computes common or special result types, warns for pointer/integer, pointer/null, bool comparison, sign comparison, shift counts, division/modulo issues, vector mismatch, and float equality, instruments pointer comparison/subtraction and UB-sensitive division/shift cases, folds initializer constants with initializer-aware folding, restores integer-constant-expression metadata, and applies `EXCESS_PRECISION_EXPR` when semantic and execution types differ.
- OpenMP/OpenACC construct finishers close retained compound statements, allocate the relevant OMP/OACC tree node, attach body/clauses, set locations, and add the statement. Cancel/cancellation-point finishers validate the named construct type from clauses before building runtime call expressions.
- `handle_omp_array_sections_1` recursively descends `OMP_ARRAY_SECTION` nodes, validates low bound and length integral types and bounds, handles pointer versus array section rules, rejects non-contiguous sections in most map-like clauses, tracks possibly zero lengths and first non-one dimensions, saves repeated low-bound evaluation, builds array references, and pushes element types for later size computation.
- The visible part of `handle_omp_array_sections` handles depend/affinity iterator wrappers, side effects in length expressions, contiguity checks, size expression construction, reduction reshaping into `MEM_REF`, map-clause size assignment, and reaches `c_omp_address_inspector::expand_map_clause` at the chunk boundary.

## State

- The initializer subsystem is driven by file-scope globals: `constructor_type`, `constructor_fields`, `constructor_index`, `constructor_max_index`, `constructor_unfilled_fields`, `constructor_unfilled_index`, `constructor_bit_index`, `constructor_elements`, `constructor_incremental`, `constructor_constant`, `constructor_simple`, `constructor_nonconst`, `constructor_erroneous`, `constructor_zeroinit`, `constructor_zero_padding_bits`, `constructor_braced_scalar`, `constructor_pending_elts`, `constructor_depth`, `constructor_decl`, `constructor_designated`, `designator_depth`, `designator_erroneous`, `constructor_stack`, `constructor_range_stack`, and `initializer_stack`.
- `struct constructor_stack` snapshots constructor traversal state across explicit and implicit brace levels, including replacement scalar value, range stack, constant/simple/nonconst/error flags, designated state, padding-zeroing state, and spelling depth.
- `struct initializer_stack` snapshots an entire nested initializer context, including constant/constexpr requirements, constructor stacks, spelling stack allocation, and the rich location used to attach missing-brace fix-its.
- `struct init_node` forms an AVL tree for pending out-of-order initializers and stores `purpose`, `value`, `origtype`, child/parent links, and balance.
- The spelling stack uses `spelling`, `spelling_base`, and `spelling_size` plus `SPELLING_STRING`, `SPELLING_MEMBER`, and `SPELLING_BOUNDS` entries to build initializer-path diagnostics.
- `c_switch_stack` holds active switch state: current `SWITCH_STMT`, original condition type, case splay-tree, binding snapshot, break flag, boolean-condition flag, and next pointer.
- Statement-expression state is carried in statement-list flags (`STATEMENT_LIST_STMT_EXPR`) plus binding helpers `c_bindings_start_stmt_expr` and `c_bindings_end_stmt_expr`.
- `build_binary_op` uses local state flags including `converted`, `common`, `shorten`, `short_shift`, `short_compare`, `int_const`, `int_operands`, `int_const_or_overflow`, `doing_div_or_mod`, `doing_shift`, `boolean_op`, `instrument_expr`, `semantic_result_type`, and `final_type` to coordinate diagnostics, folding, sanitizer insertion, and result typing.
- OpenMP array-section state is threaded through recursion as `types`, `maybe_zero_len`, `first_non_one`, clause code/map kind, `ort`, and rewritten `OMP_CLAUSE_DECL` / `OMP_CLAUSE_SIZE`.

## Dependencies

- Relies on earlier chunk functions and globals in this file: `null_pointer_constant_p`, `c_type_promotes_to`, `comptypes`, `comp_target_types`, `common_pointer_type`, `c_common_type`, `array_to_pointer_conversion`, `convert_lvalue_to_rvalue`, `default_conversion`, `lookup_field`, `lookup_field_fuzzy`, `build_array_ref`, `mark_decl_used`, `lvalue_or_else`, `c_mark_addressable`, `ep_convert_and_check`, `build_unary_op`, `build_modify_expr`, `maybe_warn_nodiscard`, `warn_for_sign_compare`, `shorten_compare`, and diagnostic wrappers defined immediately before this chunk.
- Uses GCC tree infrastructure and macros throughout: `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `TYPE_MAIN_VARIANT`, `TYPE_DOMAIN`, `TYPE_MAX_VALUE`, `TYPE_FIELDS`, `DECL_CHAIN`, `DECL_SOURCE_LOCATION`, `CONSTRUCTOR_ELTS`, `RAW_DATA_CST` accessors, `EXCESS_PRECISION_EXPR`, `C_MAYBE_CONST_EXPR`, `OMP_CLAUSE_*`, and many type predicates.
- Depends on diagnostic and pretty-printing infrastructure: `gcc_rich_location`, range labels, highlight colors, `pp_markup`, `inform`, `warning_at`, `pedwarn`, `permerror_opt`, `error_at`, option identifiers, and fix-it APIs.
- Depends on constant folding and conversion helpers: `c_fully_fold`, `fold`, `fold_build*`, `convert`, `convert_and_check`, `fold_convert_loc`, `initializer_constant_valid_p`, `constant_expression_warning`, `int_fits_type_p`, and real/MPFR conversion helpers.
- Uses memory/allocation and container utilities: `XNEW`, `XDELETE`, `XRESIZEVEC`, `alloca`, obstacks for pending initializer nodes and range stack nodes, GC vectors of `constructor_elt`, `auto_vec`, and splay trees for switch cases.
- Uses target and sanitizer facilities: address spaces, scalar storage order, vector type compatibility, hardbool attributes, `sanitize_flags_p`, ASan pointer comparison/subtraction builtins, UBSan division and shift instrumentation, and machine mode/precision queries.
- OpenMP/OpenACC handling depends on OpenMP clause enums, `user_omp_clause_code_name`, `omp_clause_code_name`, `omp_find_clause`, runtime builtins such as `BUILT_IN_GOMP_CANCEL`, `omp_parse_expr`, and `c_omp_address_inspector`, whose full behavior continues outside this chunk.

## Risks

- `convert_for_assignment` centralizes many unrelated diagnostics through large macros keyed by `errtype`; adding a new conversion context or warning can easily miss one branch or use the wrong location (`location` versus `expr_loc`).
- The pointer compatibility path intentionally allows several extensions and warning-only cases (`void *` with function pointers under pedantic, Objective-C exceptions, sign-only pointer mismatch, opaque pointers). Small changes may convert historical warnings into errors or suppress notes from `inform_for_arg` / typedef locations.
- `digest_init` and `output_init_element` both fold and classify constant-expression status. The comments acknowledge incomplete detection of expressions that fold to constants but are not arithmetic constant expressions, which is especially relevant to C23 `constexpr`.
- `check_constexpr_init` has strict representability rules for pointers, integer types, real/complex floating types, decimal/binary conversions, and signaling NaNs. It depends on the caller preserving `int_const_expr` and `arith_const_expr` from the pre-folded expression.
- Initializer state is stored in many file-scope globals and restored manually across nested stacks. Any early return in future edits must preserve stack and spelling invariants or later diagnostics and constructor output can be corrupted.
- Pending initializer AVL handling includes complex `RAW_DATA_CST` overlap splitting and deliberately avoids full deletion/rebalancing for some `#embed`-style overrides. This is performance-tolerant but subtle; off-by-one mistakes can silently alter byte initializers.
- `process_init_element` uses `goto retry` for remaining raw data and mutates `value.value`, `raw_data`, `constructor_index`, and range-stack state across iterations. Range designators plus raw byte initializers are a high-risk combination.
- Flexible array member handling is split across `digest_init`, `pop_init_level`, and `process_init_element`, with different behavior for static/non-static, top-level/nested, array-containing contexts, and C23 empty initializers.
- `build_asm_expr` accepts historical cast-stripping behavior for output operands and memory-only inputs. Diagnostics depend on parsed constraints mutating `constraint`, so later checks such as `strstr(constraint, "-")` use the parsed pointer, not necessarily the original string.
- `c_finish_return` rewrites returns of local variable addresses into a compound expression returning zero after warning. This preserves compile continuation but changes the tree shape in a way later passes must expect.
- Statement-expression result extraction walks through statement lists and cleanup wrappers manually. New statement wrapper node kinds could cause it to miss the actual last value or warn on the wrong substatement.
- `build_binary_op` has dense interactions among excess precision, integer constant-expression tracking, sanitizer instrumentation, vector operations, pointer address spaces, and warning folding under `c_inhibit_evaluation_warnings`. Reordering conversions can affect both diagnostics and generated trees.
- OpenMP array-section handling saves low bounds to avoid repeated side effects only in selected cases and separately accumulates side effects for length expressions. Non-contiguous and zero-length detection is clause-specific and can regress if new clause kinds are not added consistently.
- The chunk ends before `handle_omp_array_sections` returns from the map-clause expansion path, so risks around `c_omp_address_inspector::expand_map_clause` failure handling and clause-chain rewriting need the next chunk.

## Unresolved Cross-Chunk References

- Lines before 8195 define the diagnostic wrappers used here (`error_init`, `pedwarn_init`, `permerror_init`, `warning_init`) and earlier conversion/build helpers; their exact severity behavior and default options are needed for full diagnostic semantics.
- `convert_for_assignment` is called from earlier argument, modify-expression, and cast/build paths outside this chunk; this chunk shows the callee behavior but not all caller expectations for `fundecl`, `function`, `parmnum`, and `warnopt`.
- Parser entry points for initializer braces/designators are outside this chunk. They determine when `start_init`, `really_start_incremental_init`, `push_init_level`, `set_init_index`, `set_init_label`, `process_init_element`, `pop_init_level`, and `finish_init` are sequenced.
- `last_init_list_comma` is declared `extern` in this chunk and used for missing-brace fix-it insertion, but its producer is outside this line range.
- OpenMP clause finishing continues after line 16416. The visible code reaches `c_omp_address_inspector::expand_map_clause`, but the handling of `nc`, appended map clauses, and the final boolean return is in the next chunk.
- Later functions beginning at line 16445 (`c_clone_omp_udr`, placeholder/iterator helpers, `c_finish_omp_clauses`, and mapper handling) likely consume the array-section results created here and must be consulted for complete OpenMP clause semantics.


### chunk_2db3922f3657_0003 lines 16417-19045

# Chunk Research: chunk_2db3922f3657_0003

Source path: `sources/gcc/gcc/c/c-typeck.cc`  
Line range: 16417-19045

## Scope

This chunk starts at the final map-expansion branch of `handle_omp_array_sections`, then contains the C front end's OpenMP/OpenACC clause finalization path and several exported helper APIs near the end of `c-typeck.cc`.

The dominant body is `c_finish_omp_clauses`, which validates, canonicalizes, expands, and removes invalid `OMP_CLAUSE_*` nodes for OpenMP and OpenACC constructs. The rest of the chunk exposes mapper-clause finishing, OpenMP atomic copy construction, transaction statement construction, qualified-type construction, `va_arg` expression building, structural tree comparison, and implicit-function-declaration querying.

## APIs And Entry Points

- Tail of `handle_omp_array_sections(tree &c, enum c_omp_region_type ort)` at lines 16417-16438: after expanding a map clause through `c_omp_address_inspector::expand_map_clause`, it marks maybe-zero-length array sections and can replace the current clause node with the expanded node when duplicate detection would be unreliable for chained base-decl access.
- `c_clone_omp_udr(tree stmt, tree omp_decl1, tree omp_decl2, tree decl, tree placeholder)` clones a user-defined reduction body using `copy_body_data`, remapping OpenMP internal variables to the concrete declaration and placeholder.
- `c_find_omp_placeholder_r` and `c_find_omp_var_r` are `walk_tree` callbacks used to find placeholders or iterator-variable references inside expressions, types, aggregate fields, field offsets, and integral type bounds.
- `c_omp_finish_iterators(tree iter)` validates and folds OpenMP iterator vectors, stores folded begin/end/step/original-step expressions back into the iterator records, and returns whether clauses using the iterators should be removed.
- `c_oacc_check_attachments(tree c)` validates OpenACC `attach` and `detach` map clauses by stripping `OMP_ARRAY_SECTION` wrappers and requiring a pointer-typed base expression.
- `c_finish_omp_clauses(tree clauses, enum c_omp_region_type ort)` is the main public clause finalizer declared in `c-tree.h` and called from `c-parser.cc` for many OpenMP/OpenACC constructs.
- `c_omp_finish_mapper_clauses(tree clauses)` is the language hook target for mapper-instantiated clauses; it delegates to `c_finish_omp_clauses(clauses, C_ORT_OMP)`.
- `c_omp_clause_copy_ctor(tree clause, tree dst, tree src)` is used by OpenMP clause copy/assignment hooks. For ordinary C objects it emits `dst = src`; for `_Atomic` lvalues it emits a sequentially consistent `__atomic_load` into a temporary followed by `__atomic_store` to the destination.
- `c_finish_transaction(location_t loc, tree block, int flags)` creates a `TRANSACTION_EXPR`, applies outer/relaxed transaction flags, and adds it to the statement stream.
- `c_build_qualified_type(tree type, int type_quals, tree orig_qual_type, size_t orig_qual_indirect)` builds qualified C types, with special recursive handling for array element qualification and optional preservation of typedef-derived qualified array nodes.
- `c_build_va_arg(location_t loc1, tree expr, location_t loc2, tree type, tree type_expr)` validates and builds a `va_arg` expression for the parser.
- `c_tree_equal(tree t1, tree t2)` recursively compares two GCC `tree` nodes for structural equality under C front-end rules.
- `c_decl_implicit(const_tree fndecl)` returns `C_DECL_IMPLICIT(fndecl)`.

## Control Flow

`c_finish_omp_clauses` first removes duplicate maps for non-OpenACC regions, initializes several temporary bitmaps, scans OpenACC clauses to remember whether `async` appears, then walks the clause chain by pointer-to-link so invalid clauses can be spliced out in place. Clause expansion groups are tracked with `grp_start_p` and `grp_sentinel`; if one expanded node in a group is invalid, the whole group is removed to avoid confusing later gimplification dependency resolution.

The first-pass switch performs clause-specific validation and normalization. Generic data-sharing clauses (`shared`, `private`, `firstprivate`, `lastprivate`, `linear`, reductions, `copyprivate`, `copyin`, `uniform`, device pointer/address clauses, and inclusive/exclusive scan clauses) eventually flow through duplicate-variable checks using `generic_head`, `firstprivate_head`, `lastprivate_head`, `map_head`, `map_field_head`, `map_firstprivate_head`, `oacc_reduction_head`, and `is_on_device_head`. Some cases set `need_complete` and `need_implicitly_determined`, causing a common post-switch check for complete type, predetermined sharing, threadprivate status, and illegal const qualification.

Reduction clauses do the heaviest transformation. Array sections are normalized by `handle_omp_array_sections`, `inscan` reductions reject array sections, complete types are required, OpenACC async reductions mark declarations addressable, array objects are converted to `MEM_REF` views over computed index types, `_Atomic` element types are rejected, task reductions reject zero-sized and variable-sized element types, and built-in reductions reject invalid floating/complex operator combinations. User-defined reductions clone merge and initializer bodies with `c_clone_omp_udr`, create artificial placeholders, preserve addressability needs, wrap cloned statements in `BIND_EXPR`, and set `OMP_CLAUSE_REDUCTION_OMP_ORIG_REF` when the initializer still references the placeholder.

Linear clauses validate integral or pointer variables, reject `_Atomic`, enforce OpenMP declare-simd variable-stride restrictions, convert parameter steps to later `uniform` checks, and canonicalize pointer strides by computing the byte-distance of `ptr + step` from `ptr`. Duplicate validation for `declare simd` reuses `map_head` as the uniform-parameter bitmap.

Implicit `firstprivate` and implicit `map` clauses are moved to the end of the clause list once, preserving explicit clauses ahead of implicit ones. This reorder path builds two temporary chains for implicit maps and firstprivates, removes them from the current list, and appends them after the remaining clauses.

`depend` and `affinity` clauses process optional iterator declarations. Iterators are finalized once per iterator list and reused through `last_iterators`; failures turn the dependent expression into `error_mark_node`. Array sections are handled specially, `depend(depobj: ...)` rejects array sections, `omp_all_memory` is allowed only for `out` or `inout`, lvalues and non-bit-fields are required, `omp_depend_t` is required only for `depobj`, and successful expressions are converted through address-taking and indirect-reference rebuilding.

Map, `to`, `from`, and cache clauses parse address tokens with `omp_addr_tokenizer`, validate OpenACC attachment pointer requirements, use `c_omp_address_inspector` to check and expand supported map expressions, reject threadprivate or non-mappable bases, mark variables addressable except for firstprivate pointer maps, and manage duplicate base/field tracking. Array sections are expanded through `handle_omp_array_sections`, and non-array map clauses can be expanded into grouped map nodes by `ai.expand_map_clause`. Attach/detach clauses with no explicit size have `OMP_CLAUSE_SIZE` reset or set to zero because the size slot represents a bias for those map kinds.

Specialized clauses then update local state for deferred cross-clause checks. The function records `nowait`, `order`, `ordered`, `schedule`, `safelen`, `simdlen`, `grainsize`, `num_tasks`, `mergeable`, `nogroup`, `full`, `partial`, `detach`, and interop action/depend clauses. Some conflicts are diagnosed immediately, such as `copyprivate` with a previously seen `nowait`, `order` with an already seen `ordered`, duplicate `detach`, and `inbranch` with `notinbranch`.

After the main walk, `c_finish_omp_clauses` performs global checks and cleanup passes. It propagates iterator lists across any remaining expanded group, clamps `simdlen` down to `safelen` after diagnosing the mismatch, removes the `nonmonotonic` schedule modifier when combined with `ordered`, rejects `ordered` or `schedule` with `inscan reduction`, validates declare-simd variable steps against `uniform`, clears `inscan` markers after mixed reductions, marks maps that correspond to `target in_reduction`, validates `allocate` clauses against explicit privatization clauses, and diagnoses pairwise conflicts such as `nogroup` with reductions, `grainsize` with `num_tasks`, `full` with `partial`, `detach` with `mergeable`, detach event handles in data-sharing clauses, and interop `depend` without target-sync action clauses. It releases the bitmap obstack and returns the possibly shortened clause chain.

`c_omp_finish_iterators` is a nested-loop validator. For each iterator it rejects invalid, non-integral/non-pointer, `_Atomic`, const, missing, zero, or non-integral step forms. It casts begin/end to the iterator type, saves the original folded step, casts the operational step, converts pointer steps into signed byte distances, then walks all later iterators to reject references to the current outer iterator in their type, begin, end, or step expressions.

`c_build_qualified_type` handles arrays before scalar/object types. For arrays it recursively qualifies the element type, tries to reuse an existing variant with matching stripped-array qualifiers, name, context, and attributes, or builds a variant copy that preserves address space, reverse-storage-order canonical handling, and structural-equality requirements. For non-arrays it rejects invalid `restrict`, delegates to `build_qualified_type` unless an original qualified type is being preserved, asserts variable-size flags remain consistent, and clears incomplete-var lists on non-main record/union/enum variants.

`c_tree_equal` strips leading `NON_LVALUE_EXPR`, checks code and constant type compatibility, then handles specific tree codes before falling back to class-based operand recursion. Constants compare by value, constructors compare element-by-element, calls compare callee and arguments, target expressions treat unallocated anonymous temporaries as wildcards, component refs require the same field declaration, declaration and identifier nodes only match by pointer identity already handled at the top, conversions require compatible result types, expression classes compare selected operands, and type nodes use `comptypes`.

## State And Ownership

- `c_finish_omp_clauses` owns only transient validation state. It mutates the incoming clause chain in place by rewriting `OMP_CLAUSE_CHAIN` links, clause declarations, sizes, iterator fields, map/reduction flags, and schedule/reduction modifiers.
- The duplicate-detection bitmaps are keyed by `DECL_UID`. Their meanings are context-dependent: `map_head` also acts as `uniform_head` for `C_ORT_OMP_DECLARE_SIMD`, and `oacc_reduction_head` is also reused for nontemporal or target in-reduction tracking depending on region type.
- `grp_start_p` and `grp_sentinel` model ownership of expanded map-clause groups. A removal inside an expanded group rewrites the original group start to the sentinel, effectively dropping every generated node in that group.
- `last_iterators` and `last_iterators_remove` cache iterator validation across adjacent clauses sharing the same iterator list, avoiding repeated folding and diagnostics.
- User-defined reduction finalization replaces `OMP_CLAUSE_REDUCTION_PLACEHOLDER` from the parser-provided `TREE_VEC` description with a new artificial `VAR_DECL` placeholder and fills `OMP_CLAUSE_REDUCTION_MERGE`, `OMP_CLAUSE_REDUCTION_INIT`, optional `OMP_CLAUSE_REDUCTION_DECL_PLACEHOLDER`, and addressability flags.
- `c_omp_clause_copy_ctor` creates a temporary variable for atomic copies and suppresses warnings on that temporary. It constructs builtin call parameter vectors locally and returns an expression tree; it does not itself emit statements.
- `c_build_qualified_type` can create new type variants and canonical types, and it preserves or clears type metadata such as `TYPE_ADDR_SPACE`, `TYPE_CANONICAL`, `TYPE_REVERSE_STORAGE_ORDER`, and `C_TYPE_INCOMPLETE_VARS`.
- `c_build_va_arg` may force evaluation of the `va_list` expression and then a trap for array types under C99, returning a compound expression whose final value is a compound literal of the requested array type.

## Dependencies

- This chunk depends on the GCC tree representation and front-end macros: `tree`, `TREE_CODE`, `TREE_TYPE`, `OMP_CLAUSE_*` accessors, `TYPE_*` accessors, `DECL_*` accessors, `VAR_P`, `PARM_DECL`, `MEM_REF`, `OMP_ARRAY_SECTION`, and the tree-code class system.
- OpenMP/OpenACC validation depends on helpers and constants defined elsewhere in GCC: `omp_remove_duplicate_maps`, `handle_omp_array_sections_1`, `omp_parse_expr`, `omp_access_chain_p`, `c_omp_address_inspector`, `omp_mappable_type`, `c_omp_predetermined_sharing`, `c_omp_predefined_variable`, `c_omp_depend_t_p`, `c_omp_interop_t_p`, `user_omp_clause_code_name`, `omp_clause_code_name`, and the `GOMP_MAP_*` and `C_ORT_*` enums.
- Clause expression normalization uses C front-end builders and folders: `require_complete_type`, `build_c_cast`, `c_fully_fold`, `save_expr`, `pointer_int_sum`, `fold_build2_loc`, `fold_convert`, `build_fold_addr_expr`, `build_unary_op`, `build_indirect_ref`, `c_build_array_type`, and `c_build_pointer_type`.
- User-defined reduction cloning depends on middle-end inline-copy utilities: `copy_body_data`, `hash_map<tree, tree>`, `copy_tree_body_r`, `copy_decl_no_change`, `CB_CGE_DUPLICATE`, `DECL_STRUCT_FUNCTION`, and `current_function_decl`.
- Atomic copy construction depends on generic atomics builtins and call construction: `really_atomic_lvalue`, `create_tmp_var`, `builtin_decl_explicit`, `BUILT_IN_ATOMIC_LOAD`, `BUILT_IN_ATOMIC_STORE`, `MEMMODEL_SEQ_CST`, and `c_build_function_call_vec`.
- Public declarations and hooks are outside this chunk: `c-tree.h` declares several APIs, and `c-objc-common.h` maps OpenMP language hooks to `c_omp_clause_copy_ctor` and `c_omp_finish_mapper_clauses`.
- Parser callers in `c-parser.cc` feed `c_finish_omp_clauses` for OpenMP/OpenACC region kinds, `c_build_va_arg` for `va_arg`, and `c_tree_equal` for OpenMP atomic parsing.

## Risks And Edge Cases

- The chunk begins in the middle of `handle_omp_array_sections`; the local tail shows map expansion and duplicate-detection bypass behavior, but the full size/contiguity computation is in the previous chunk.
- `c_finish_omp_clauses` is a very broad switch with context-sensitive bitmap reuse. A change to one clause class can accidentally affect another region mode, especially where `map_head`, `aligned_head`, and `oacc_reduction_head` have alternate meanings.
- Clause removal during grouped map expansion is intentionally coarse. It avoids later gimplifier confusion, but a single diagnostic in one generated clause silently drops all nodes in that expansion group.
- Duplicate detection is explicitly skipped or weakened for chained base-decl access in some map expressions because duplicate detection is known not to work properly there. That creates a visible correctness gap for complex map expressions.
- OpenACC and OpenMP duplicate semantics diverge in several branches. The same declaration can be accepted, rejected, or silently removed depending on `ort`, `openacc`, implicit-map status, and whether the declaration is tracked as a whole object or field base.
- `c_omp_finish_iterators` uses `orig_qual_indirect - 1` style recursion indirectly through array qualification elsewhere and assumes iterator vector slots have expected shapes. Badly formed parser input is mostly represented as `error_mark_node`, but malformed internal trees could still reach unchecked `TREE_VEC_ELT` access.
- Pointer iterator and pointer linear steps are converted to byte-distance expressions by constructing `ptr + step` and subtracting the original pointer as `sizetype`. This is front-end canonicalization rather than target execution, but it is sensitive to pointer arithmetic folding behavior.
- Reduction array handling rejects several zero-size cases, but some checks rely on `TYPE_SIZE_UNIT` being non-null and constant only after transformations. Variable-length reduction element types still fall into a `sorry` path for array `MEM_REF` reductions.
- User-defined reduction cloning mutates statement trees through `walk_tree` and wraps them in `BIND_EXPR`. Its correctness depends on the parser-provided `TREE_VEC` layout and on inline-copy machinery preserving the needed semantics while remapping only the two UDR declarations.
- `uses_allocators` validates allocator, memspace, and traits by checking enum/record type identifier strings such as `omp_allocator_handle_t`, `omp_memspace_handle_t`, and `omp_alloctrait_t`. This is direct and readable but depends on front-end type naming consistency.
- `c_build_qualified_type` decrements `orig_qual_indirect` when recursing through arrays. Callers must pass a sensible depth when `orig_qual_type` is relevant; otherwise unsigned underflow is possible in the parameter value, though the visible code only tests it against zero.
- `c_build_va_arg` intentionally creates a trap for C99 array `va_arg` use while still evaluating side effects. This unusual result tree can surprise later passes if they assume `va_arg` always lowers to `VA_ARG_EXPR`.
- `c_tree_equal` returns false for declarations and identifiers unless pointer equality was already true. That is appropriate for parser structural checks, but it is not alpha-equivalence and should not be reused for broader semantic identity comparisons.
- `c_tree_equal` calls `gcc_unreachable` for unsupported tree-code classes. New tree codes/classes added elsewhere must be audited before they can safely reach this helper.

## Unresolved Cross-Chunk References

- The body of `handle_omp_array_sections` and `handle_omp_array_sections_1` begins before line 16417; the current chunk only shows their final map-expansion behavior.
- `c_omp_address_inspector`, `omp_addr_tokenizer`, `omp_parse_expr`, and `omp_expand_map_clause`-related logic are defined earlier or elsewhere and are needed to fully explain supported map expression shapes.
- Parser construction of clause nodes, iterator vectors, UDR `TREE_VEC` layouts, mapper placeholders, and implicit clause ordering is outside this chunk, mostly in `c-parser.cc` and earlier OpenMP helpers.
- The full semantics of region flags such as `C_ORT_OMP`, `C_ORT_ACC`, `C_ORT_OMP_TARGET`, `C_ORT_OMP_DECLARE_SIMD`, `C_ORT_OMP_INTEROP`, and `C_ORT_OMP_EXIT_DATA` are declared outside this range.
- Gimplification consumers of the rewritten clause chain, especially `omp_resolve_clause_dependencies`, mapper instantiation in `gimplify.cc`, and later lowering of expanded map/reduction clauses, are outside this chunk.
- The language-hook declarations in `c-tree.h` and hook bindings in `c-objc-common.h` explain how `c_omp_finish_mapper_clauses` and `c_omp_clause_copy_ctor` are reached, but their surrounding hook dispatch is not in this chunk.
- Callers of `c_build_qualified_type` throughout `c-decl.cc`, `c-parser.cc`, and earlier parts of `c-typeck.cc` determine when `orig_qual_type` and `orig_qual_indirect` are meaningful.
- `c_tree_equal` is used by OpenMP atomic parsing in `c-parser.cc`; the parser-side invariants for which tree forms are compared are not visible here.

