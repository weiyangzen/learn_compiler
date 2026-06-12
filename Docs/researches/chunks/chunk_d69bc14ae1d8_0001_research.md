# Chunk Research: chunk_d69bc14ae1d8_0001

Source path: `sources/gcc/gcc/c-family/c-common.cc`  
Line range: 1-8017

## Scope

This chunk covers the first 8,017 lines of GCC's shared C-family front-end support file. It includes global C-family option state, reserved-word metadata, common tree/type construction helpers, string and vector builtin helpers, conversion and sequence-point diagnostics, builtin type/function initialization, switch/case support, argument checking for attributes and selected builtins, parser/preprocessor diagnostic bridges, `offsetof` and incomplete-array completion, `va_arg` construction, and the opening part of generic atomic builtin size validation. The chunk ends inside `get_atomic_generic_size`, before its qualifier diagnostics and callers.

## APIs and Entry Points

- Global front-end state exported from this translation unit includes `parse_in`, `c_default_pointer_mode`, `c_global_trees`, preprocessing flags (`flag_no_line_commands`, `flag_no_output`, `flag_dump_macros`, `flag_dump_includes`, `flag_pch_preprocess`, `pch_file`), C dialect flags (`flag_iso`, `flag_isoc94`, `flag_isoc99`, `flag_isoc11`, `flag_isoc23`, `flag_isoc2y`, `flag_hosted`), ObjC knobs (`print_struct_values`, `constant_string_class_name`), C++ knobs (`warn_abi_version`, `cxx_dialect`, `max_tinst_depth`), reserved identifier table pointer `ridpointers`, function-name factory hook `make_fname_decl`, and diagnostic/control flags `c_inhibit_evaluation_warnings`, `in_late_binary_op`, and `override_libcpp_locations`.
- Keyword and feature metadata are published through `c_common_reswords`, `num_c_common_reswords`, `c_addr_space_name`, `fname_vars`, `has_feature_table`, and `visibility_options`. This chunk defines the language masks for C, C++, ObjC, extension, and future-dialect keywords.
- Function-name pseudo-variable APIs are `start_fname_decls`, `finish_fname_decls`, `fname_as_string`, and `fname_decl`. They manage lazy `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` declarations using `saved_function_name_decls` and the front-end hook `make_fname_decl`.
- String APIs include `fix_string_type`, internal `get_cpp_ttype_from_string_type`, global `g_string_concat_db`, and `c_get_substring_location`. They assign array types to string constants and map substring requests back through libcpp string-concatenation location data.
- Vector builtin helpers include `bool_promoted_to_int_p`, `vector_targets_convertible_p`, `vector_types_convertible_p`, `c_build_vec_perm_expr`, `c_build_shufflevector`, and `c_build_vec_convert`.
- Conversion and arithmetic helpers include `c_common_get_narrower`, `shorten_binary_op`, `unsafe_conversion_p`, `convert_and_check`, `binary_op_error`, internal `expr_original_type`, `shorten_compare`, `pointer_int_sum`, `c_wrap_maybe_const`, `decl_with_nonnull_addr_p`, and `c_common_truthvalue_conversion`.
- Sequence-point diagnostics are implemented by internal `tlist`/`tlist_cache` data structures plus `verify_tree`, `verify_tree_lim_r`, and public `verify_sequence_points`.
- Common type APIs include `c_common_type_for_size`, `c_common_fixed_point_type_for_size`, `registered_builtin_types`, `c_common_type_for_mode`, `c_common_unsigned_type`, `c_common_signed_type`, `c_common_signed_or_unsigned_type`, `c_build_bitfield_integer_type`, `c_register_builtin_type`, `c_apply_type_quals_to_decl`, `c_common_get_alias_set`, `c_sizeof_or_alignof_type`, `c_alignof_expr`, `c_countof_type`, `c_maxof_type`, and `c_minof_type`.
- Builtin setup APIs include `def_fn_type`, `c_define_builtins`, `c_get_ident`, `c_common_nodes_and_builtins`, `set_compound_literal_name`, `build_va_arg`, `disable_builtin_function`, `def_builtin_1`, `builtin_type_for_size`, and `c_stddef_cpp_builtins`. Static tables are generated from `builtin-attrs.def`, `builtin-types.def`, and `builtins.def`.
- Switch, label, and control-flow helpers include `c_promoting_integer_type_p`, `self_promoting_args_p`, `strip_pointer_operator`, `strip_pointer_or_array_types`, `case_compare`, `c_add_case_label`, `c_switch_covers_all_cases_p`, `c_block_may_fallthru`, `finish_label_address_expr`, and `boolean_increment`.
- Attribute/call argument diagnostics include `check_user_alignment`, `c_determine_visibility`, `check_function_arguments`, `check_function_arguments_recurse`, `get_attribute_operand`, `parse_optimize_options`, `attribute_fallthrough_p`, and `check_builtin_function_arguments`, plus internal nonnull/sentinel/restrict helpers.
- Parser/preprocessor and layout helpers include `c_parse_error`, `c_option_is_from_cpp_diagnostics`, `c_cpp_diagnostic`, `c_common_to_target_charset`, `fold_offsetof`, `complete_array_type`, `complete_flexible_array_elts`, and `c_common_mark_addressable_vec`.
- Overloaded builtin helpers introduced near the end include `speculation_safe_value_resolve_call`, `speculation_safe_value_resolve_params`, `speculation_safe_value_resolve_return`, `sync_resolve_size`, `sync_resolve_params`, `sync_resolve_return`, and the partial `get_atomic_generic_size`.

## Control Flow

Initialization flows from `c_common_nodes_and_builtins`: it calls `build_common_tree_nodes`, records C-family builtin scalar, integer, floating, fixed-point, complex, string, `va_list`, `nullptr`, and special pointer types, asks target hooks for types and stack-protector declarations, then calls `c_define_builtins`. `c_define_builtins` expands `builtin-types.def` into function types, initializes default attribute trees via `c_init_attributes`, expands `builtins.def` through `def_builtin_1`, then invokes `targetm.init_builtins` and `build_common_builtin_nodes`.

Expression validation flows are mostly tree-code dispatchers. `c_common_truthvalue_conversion` strips location wrappers, handles already-boolean/comparison/logical nodes, warns on suspicious integer boolean contexts, distributes conditional conversions in C, preserves C++ cases to avoid premature folding, and finally builds a `NE_EXPR` against zero or decomposes complex values. `shorten_compare` strips widening conversions, canonicalizes constants to the RHS, folds always-true/false limited-range comparisons, then rewrites operands to a comparison type and sets the result type to `truthvalue_type_node`.

Vector builtin builders validate operand vector-ness, element compatibility, subpart counts, and mask/index validity before constructing `VEC_PERM_EXPR`, `BIT_FIELD_REF`/`TARGET_EXPR`, `VIEW_CONVERT_EXPR`, or an internal `IFN_VEC_CONVERT` call. In C mode they explicitly fold operands and wrap non-constant-foldable results in `C_MAYBE_CONST_EXPR`; C++ mode avoids that wrapper.

Sequence-point checking uses a recursive walker with two lists of references: accesses before a sequence point and accesses not ordered by one. `verify_sequence_points` first bounds traversal with `verify_tree_lim_r` at 1024 nodes, then initializes an obstack-backed tlist arena, calls `verify_tree`, reports collisions with `warn_for_collisions`, and frees all tlist allocations. `verify_tree` encodes sequencing rules for `COMPOUND_EXPR`, logical operators, conditionals, assignments, calls, increments/decrements, `SAVE_EXPR`, C++17 shift/array sequencing, and default operand recursion.

Switch/case handling flows through `c_add_case_label`: it creates a label, checks the switch condition, rejects pointer case values, diagnoses GNU range extensions as appropriate for dialect flags, validates/converts/folds case values, normalizes single-element ranges, checks overlap with an ordered splay tree, inserts a `CASE_LABEL_EXPR`, and emits a fallback label when the first case is invalid. `c_switch_covers_all_cases_p` separately scans the splay tree to decide whether case labels cover the whole integral domain.

Function-call checking first honors global warning inhibition. `check_function_arguments` invokes nonnull checks, format checks, sentinel validation, and restrict checks; builtin sprintf-like functions are left to a later pass. `check_function_arguments_recurse` strips harmless conversions, follows `format_arg` calls, and explores conditional arms before invoking a callback. `check_builtin_function_arguments` dispatches selected normal builtins to arity and type-specific validators while forwarding machine-dependent builtins to `targetm.check_builtin_call`.

Near the chunk end, overloaded builtin resolution helpers validate generic `__builtin_speculation_safe_value`, legacy/new `__sync_*` and `__atomic_*` parameter shapes. `get_atomic_generic_size` starts by selecting expected parameter counts, memory-model counts, and output-pointer bitsets for generic atomic load/store/exchange/compare-exchange, validates the first pointer argument and its object size, then begins validating that remaining pointer arguments have constant-size pointees matching the first. Its body continues past line 8017.

## State and Data

- `c_global_trees` is the shared tree-node storage backing many named `*_type_node`, string type, function-name, and builtin nodes declared in headers.
- `ridpointers` maps `RID_*` reserved IDs to identifier nodes. It is consumed by keyword/type registration, address-space naming, and `c_common_nodes_and_builtins`.
- `saved_function_name_decls` is manipulated indirectly by the function-name helpers and stores nested lazy declarations plus statement-list side effects for function-name variables.
- `g_string_concat_db` stores string literal concatenation metadata for substring location mapping.
- `registered_builtin_types` accumulates builtin types registered by language hooks and is consulted by `c_common_type_for_size` and `c_common_type_for_mode`.
- `built_in_attributes` and `builtin_types` are temporary initialization arrays populated from GCC definition files. `builtin_types` is explicitly zeroed after initialization because it is not GC-rooted.
- Sequence-point state uses `tlist_obstack`, `tlist_firstobj`, `warned_ids`, and `save_expr_cache`; they are reset per `verify_sequence_points` invocation.
- Builtin disabling uses a process-lifetime linked list `disabled_builtins`.
- `compound_literal_number` monotonically generates private compound-literal names.
- `optimize_args` stores GC-visible strings while parsing `optimize` attribute/pragma options, then is truncated after option decoding.
- `visibility_options` and `default_visibility` drive `c_determine_visibility`, including whether a pragma explicitly specified visibility.

## Dependencies

This code is deeply tied to GCC's tree IR, diagnostics, libcpp, target hooks, and language hooks. It depends on tree construction/folding APIs (`build*`, `fold*`, `convert`, `layout_type`, `type_hash_canon`), diagnostic APIs (`error_at`, `warning_at`, `pedwarn`, `inform`, rich locations, option IDs), C-family headers (`c-common.h`, `c-objc.h`, `c-spellcheck.h`), middle-end helpers (`gimple-expr.h`, `tree-inline.h`, `gimplify.h`), target hooks (`targetm.*`), language hooks (`lang_hooks.*`), libcpp token/string/diagnostic APIs, and generated definition tables (`builtin-attrs.def`, `builtin-types.def`, `builtins.def`, `gt-c-family-c-common.h` outside this chunk).

Target macros such as `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WINT_TYPE`, `INT*_TYPE`, `UINT*_TYPE`, `PID_TYPE`, mode constants, decimal/fixed-point mode support, pointer size, character size, and object-file alignment limits shape many branches. The chunk also relies on external globals and functions defined in other front-end files, including `record_builtin_type`, `lookup_label`, `add_stmt`, `check_function_format`, `warn_for_restrict`, `warnings_for_convert_and_check`, `c_fully_fold`, `default_conversion`, and `c_build_qualified_type`.

## Risks and Edge Cases

- Many routines return `error_mark_node` or suppress diagnostics when `complain` is false. Callers must preserve that convention or risk duplicate diagnostics, misleading errors, or ICEs after failed validation.
- `fix_string_type` mutates oversized string constants by truncating their buffer and `TREE_STRING_LENGTH`; this depends on safe writable string storage and careful character-size accounting.
- `vector_types_convertible_p` uses a static `emitted_lax_note`, so only the first lax-vector diagnostic note is emitted process-wide.
- `c_build_shufflevector` pads vectors and may wrap lowpart extraction in a `TARGET_EXPR`; changes around vector sizes or mask semantics can affect gimplification and PR101530-style non-top-level `BIT_FIELD_REF` handling.
- Conversion-warning logic in `unsafe_conversion_p`, `shorten_binary_op`, and `shorten_compare` is sensitive to signedness, precision, `_BitInt`, complex constants, folded forms, and C++ scoped enums. Small changes can cause either missed warnings or spurious `-Wconversion`/`-Wtype-limits` diagnostics.
- Sequence-point diagnostics are intentionally bounded by `verify_sequence_points_limit` because recursion and list merging can become expensive. Large expressions silently skip this warning path after the limit.
- `c_common_signed_or_unsigned_type` has special handling for pre-C2Y signed `_BitInt(1)`, enum modes, bit-field precision, fixed-point variants, and nonstandard integer types. Incorrect canonicalization here can alter ABI-facing type identity or alias sets.
- `c_common_get_alias_set` caches alias sets between signed/unsigned integer variants. For lazily created `_BitInt` or nonstandard integer types, GC/canonicalization behavior is part of the design.
- `pointer_int_sum` defers overflow warnings and deliberately ignores pointer-arithmetic multiplication overflow after building pointer-plus expressions; misuse outside pointer arithmetic could hide real signed-overflow diagnostics.
- Builtin initialization depends on table order and target hooks. `builtin_types` entries may be `error_mark_node` to avoid later crashes when target-specific type sizes are unavailable.
- `build_va_arg` has detailed special cases for targets whose canonical `va_list` is an array. Passing by value is normalized differently for array vs pointer-to-array-element forms.
- `check_function_restrict` temporarily marks `TREE_VISITED` on folded arguments and must clear it; early exits or future changes around this state can leak visitation marks.
- `parse_optimize_options` rebuilds command-line option state by merging decoded optimize options with saved options, then calls `decode_options` and `targetm.override_options_after_change`; invalid filtering must remain strict to prevent non-optimization options via attributes/pragmas.
- `complete_array_type` canonicalizes a completed array type while preserving front-end language flags and can reject overflowed sizes. Constructor indexing, `RAW_DATA_CST`, empty initializers, qualified elements, and structural equality all affect the resulting type.
- `get_atomic_generic_size` is cut off mid-block; current chunk shows pointer/size checks but not qualifier write checks, memory-model checks, lock-free size handling, or final return policy.

## Unresolved Cross-Chunk References

- `get_atomic_generic_size` starts at line 7873 and continues beyond this chunk. Lines 8015-8017 open a diagnostic block that checks pointee qualifiers; the full const/volatile output rules and return path are in the next chunk.
- The declarations visible after this chunk include additional atomic helpers (`get_atomic_generic_size`, exchange/compare-exchange/load/store processing, `_BitInt` atomic fetch fallback) and `resolve_overloaded_builtin`; only the setup and early validation logic are covered here.
- Earlier functions call front-end-specific hooks and helpers whose definitions are outside this chunk: `make_fname_decl`, `record_builtin_type`, `c_fully_fold`, `warnings_for_convert_and_check`, `build_binary_op`, `default_conversion`, `check_function_format`, `warn_for_restrict`, and many language/target hook callbacks.
- Feature registration for `__has_feature`/`__has_extension` is only represented by static generic table data in this chunk; the dynamic `feature_map` implementation appears later in the file.
- Keyword classifier helpers, vector binary compatibility checks, include-fixit helpers, braced-list string conversion, flexible-array policy helpers, and hardbool attribute slow paths are outside this chunk even though some earlier definitions rely on shared globals and types they use.

