# Chunk Research: chunk_1959ce40e0a6_0002

Source path: `sources/gcc/gcc/c-family/c-common.cc`
Line range: 8018-10693

## Scope

This chunk starts inside the tail of `get_atomic_generic_size` and then covers the shared C/C++ implementation for overloaded atomic and sync builtins, vector compatibility and scalar-to-vector conversion helpers, typedef/debug bookkeeping, tree-vector cache utilities, keyword classification helpers, diagnostics fix-it helpers, braced initializer conversion to strings, early debug finalization, flexible array classification, `__has_feature`/`__has_extension` feature registration, and the final generated GTY include.

## APIs and Entry Points

- `add_atomic_size_parameter`: prepends a `size_t` object-size argument to generic `__atomic_*` argument vectors for libatomic ABI calls. It either mutates `params` in place or rebuilds the function call if vector capacity is insufficient.
- `atomic_size_supported_p`: recognizes lock-free inline/libatomic-supported natural sizes: 1, 2, 4, 8, and 16 bytes when `TImode` is supported by the target.
- `resolve_overloaded_atomic_exchange`, `resolve_overloaded_atomic_compare_exchange`, `resolve_overloaded_atomic_load`, `resolve_overloaded_atomic_store`: transform generic `__atomic_*` builtins either into `_N` builtin forms or generic library-call ABI form.
- `atomic_bitint_fetch_using_cas_loop`: lowers unsupported-width `_BitInt` atomic fetch/update operations into an `__atomic_load` plus compare-exchange loop.
- `resolve_overloaded_builtin`: main dispatcher for overloaded builtins handled in this chunk, including speculation-safe value, generic atomic builtins, atomic `_N` builtins, and legacy `__sync_*` builtins.
- `vector_types_compatible_elements_p`: checks whether two GNU vector element types can be used together in binary operations without conversion.
- `check_missing_format_attribute`: detects function-pointer assignments/conversions where the left side lacks a `format` attribute present on the right side.
- `set_underlying_type` and `user_facing_original_type_p`: manage typedef variants and determine when diagnostics should expose original typedef-expanded types.
- Tree vector helpers: `make_tree_vector`, `release_tree_vector`, `make_tree_vector_single`, `make_tree_vector_from_list`, `append_ctor_to_tree_vector`, `make_tree_vector_from_ctor`, and `make_tree_vector_copy`.
- Keyword helpers: `keyword_begins_type_specifier`, `keyword_is_type_qualifier`, `keyword_is_storage_class_specifier`, `keyword_is_decl_specifier`; private helper `keyword_is_function_specifier`.
- `c_common_init_ts`: registers language-specific tree node layout categories.
- `build_userdef_literal`: builds a `USERDEF_LITERAL` node.
- `convert_vector_to_array_for_subscript`: rewrites GNU vector subscripting as array subscripting via `VIEW_CONVERT_EXPR`.
- `scalar_to_vector`: decides whether one operand of a vector operation should be splatted/converted to the other vector type.
- Alignment and aggregate helpers: `max_align_t_align`, `cxx_fundamental_alignment_p`, `pointer_to_zero_sized_aggr_p`.
- Diagnostics helpers: `reject_gcc_builtin`, `invalid_array_size_error`, `valid_array_size_p`, `cb_get_source_date_epoch`, `cb_get_suggestion`, `maybe_suggest_missing_token_insertion`, `maybe_emit_indirection_note`, `maybe_add_include_fixit`.
- Floating evaluation helpers: `excess_precision_mode_join`, `c_flt_eval_method`, and private `c_ts18661_flt_eval_method` / `c_c11_flt_eval_method`.
- Initializer conversion helpers: public `braced_lists_to_strings`, private overload `braced_lists_to_strings(type, ctor, member)`, and `braced_list_to_string`.
- Debug/flexible-array/feature helpers: `c_common_finalize_early_debug`, `c_flexible_array_member_type_p`, `c_strict_flex_array_level_of`, `c_common_register_feature`, `has_feature_p`, and private `init_has_feature`.
- `c_hardbool_type_attr_1`: slow path for extracting `hardbool` false/true values from type metadata.

## Control Flow

The opening section completes `get_atomic_generic_size`. It rejects writing through const-qualified output arguments, disallows volatile-qualified non-first operands, validates trailing memory-model operands as integral, and warns for constant memory models whose base value is outside `MEMMODEL_LAST`. In C++ these qualifier violations are errors when `complain` is true; in C they are pedwarns.

Generic atomic overload resolution follows a common decision tree. Each resolver calls `get_atomic_generic_size`; size zero means an error marker return. Unsupported sizes are converted to generic libatomic ABI by adding a leading size parameter. Supported sizes rewrite the call to the corresponding `_N` builtin shape by view-converting object pointers to an integer type of the exact byte width and, for load/exchange, returning an lvalue target in `new_return` so the dispatcher can assign the `_N` result into the user-provided result pointer.

`resolve_overloaded_builtin` first delegates machine-dependent builtins to `targetm.resolve_overloaded_builtin`. For normal builtins it handles `__builtin_speculation_safe_value`, then generic atomic builtins, then atomic `_N` and `__sync_*` forms. Generic atomic functions are normalized into `_N` forms unless they have to remain generic library calls. For fetch/update operations, `_BitInt` widths reported by `sync_resolve_size` as `-1` are expanded into the compare-exchange loop in `atomic_bitint_fetch_using_cas_loop`. Otherwise, the dispatcher computes the sized builtin code by offsetting `orig_code` with `exact_log2(n) + 1`, validates/retypes parameters, builds the function call, resolves the return type, suppresses unused-value warnings for fetch operations, and performs any `new_return` assignment needed for generic load/exchange lowering.

`atomic_bitint_fetch_using_cas_loop` builds a statement expression using temporary variables for address, value, and memory model when those inputs have side effects. It emits a relaxed `__atomic_load`, computes `newval` from `old` and the requested operation, emits `__atomic_compare_exchange`, branches to `done` on success, and loops otherwise. It returns either the old or new value depending on whether the original builtin was fetch-op or op-fetch.

The middle of the chunk provides mostly direct helper routines. Vector helpers compare signed main variants of element types, allow some opaque vector compatibility by code and precision, convert vector subscripts to array refs, and classify scalar-to-vector conversions by operation kind while reporting unsafe truncation when requested. Typedef helpers create unique variant types for typedef names and decide whether looking through typedefs improves diagnostics. Tree-vector helpers implement a small GC vector cache and convert lists/constructors to `vec<tree, va_gc>`.

Diagnostics helpers have two notable flows. Missing-token fix-its classify token insertion as before-next or after-previous, add a fix-it through `rich_location`, and replace the primary diagnostic range with the fix-it location when possible. Include fix-its are idempotent per file/header using `added_includes`; they locate the insertion point by scanning line maps up to the diagnostic location, insert `#include HEADER\n`, and optionally move the primary location to the inserted include.

`braced_list_to_string` attempts to turn character array constructors into `STRING_CST`. It rejects unsupported target/host char precision combinations, unknown non-member sizes, zero-length arrays, nonconstant or huge sparse cases, and out-of-bound elements. If conversion fails after seeing `RAW_DATA_CST`, it may still compact adjacent raw data and matching scalar elements back into longer raw-data runs. The recursive `braced_lists_to_strings` applies this to arrays, arrays of arrays, and record/union member initializers.

The ending feature flow lazily initializes `feature_map` from `has_feature_table`, filtered by active sanitizers, then calls `c_family_register_lang_features` for frontend-specific additions. `has_feature_p` canonicalizes the requested identifier and returns true for extensions only when either strict mode is false or the registered entry is a real feature.

## State and Data Structures

- `params` vectors are frequently mutated in place during builtin lowering: arguments are replaced, moved, truncated, or prepended. Several helpers rely on earlier arity validation to make direct index access safe.
- `new_return` is a protocol between generic atomic resolvers and `resolve_overloaded_builtin`: null means no special return handling, `error_mark_node` means diagnosis already failed, and a non-null lvalue means assign the rewritten `_N` result into that destination and convert to `void`.
- `_BitInt` CAS lowering creates raw temporaries, marks address-taken temporaries addressable, suppresses warnings on internal temporaries, and builds labels/gotos in a statement list.
- `tree_vector_cache` is a GC-managed cache of small `vec<tree, va_gc>*` objects. Vectors with allocation size at least 16 are freed instead of cached.
- `added_includes` is a process-global hash map from source filename pointers to per-file sets of header strings already suggested by fix-its.
- `feature_map` is a lazily allocated `hash_map<tree, bool>` keyed by canonicalized feature identifiers, where true means feature and false means extension.
- Typedef state is stored in `DECL_ORIGINAL_TYPE`, `TYPE_NAME`, `TYPE_STUB_DECL`, and `TREE_TYPE` of the `TYPE_DECL`.
- Braced initializer conversion mutates constructor elements when compacting `RAW_DATA_CST` sequences and may truncate the constructor element vector on fallback.

## Dependencies

This chunk depends heavily on GCC tree APIs and global frontend/target state: `tree`, `vec`, `location_t`, `rich_location`, `gcc_rich_location`, `build*` tree constructors, `TREE_*`/`TYPE_*`/`DECL_*` accessors, `CONSTRUCTOR_*`, `RAW_DATA_*`, `line_table`, `global_dc`, and diagnostic functions such as `error_at`, `warning_at`, `pedwarn`, and `inform`.

Atomic lowering relies on earlier helpers in the same file outside this chunk: `get_atomic_generic_size` begins before line 8018, and the dispatcher also calls `speculation_safe_value_resolve_call`, `speculation_safe_value_resolve_params`, `speculation_safe_value_resolve_return`, `sync_resolve_size`, `sync_resolve_params`, and `sync_resolve_return`, all defined earlier in `c-common.cc`. It also depends on builtin codes and declarations from GCC's builtin machinery, `targetm` hooks, memory-model constants, and language checks such as `c_dialect_cxx`.

Vector and conversion helpers depend on frontend type compatibility functions such as `c_common_signed_type`, `gnu_vector_type_p`, `lvalue_p`, `unsafe_conversion_p`, `c_common_mark_addressable_vec`, and scalar/vector type predicates. Array-size diagnostics rely on `valid_constant_size_p`, `max_object_size`, and enum `cst_size_error`.

Feature registration depends on `has_feature_table`, `hf_feature_info`, `HF_FLAG_*`, `flag_sanitize`, `canonicalize_attr_name`, and `c_family_register_lang_features`, defined elsewhere. Selftests depend on other c-family selftest entry points such as `c_format_cc_tests`, `c_indentation_cc_tests`, `c_pretty_print_cc_tests`, `c_spellcheck_cc_tests`, `c_opt_problem_cc_tests`, and `diagnostics::selftest::context_cc_tests`.

The final `#include "gt-c-family-c-common.h"` imports generated garbage-collector metadata for GTY roots in this file, including static globals declared in this chunk.

## Risks and Edge Cases

- The chunk begins mid-function. The meaning of `outputs`, `n_model`, and `n_param` in the qualifier and memory-model checks comes from pre-8018 switch logic, so local reasoning must account for that earlier setup.
- Generic atomic lowering assumes `get_atomic_generic_size` has validated arity and pointer sizes. Incorrect earlier validation would make the direct `(*params)[i]` accesses unsafe.
- `add_atomic_size_parameter` may rebuild the whole call if the vector lacks space. Callers must treat a non-null return as a completed external-call expression, not continue mutating the old parameter vector.
- The view-convert based atomic rewrites risk padding-bit preservation issues; comments explicitly call this out for generic exchange and compare-exchange desired values.
- `_BitInt` fetch/update lowering intentionally uses a CAS loop and different failure memory model behavior for release/acq_rel constants. Side-effect preservation depends on wrapping only side-effecting operands in temporaries before the loop.
- `tree_vector_cache` only caches small vectors. Callers must release vectors through `release_tree_vector` for cache reuse; GC ownership means leaks are tolerated but can affect memory behavior.
- `braced_list_to_string` has many conservative bailouts. It also mutates constructors during `RAW_DATA_CST` compaction, so callers should not assume the original constructor shape is preserved when conversion fails.
- `maybe_add_include_fixit` uses pointer identity for file keys but string hashing for headers. The comments document why filenames are libcpp-owned; use with non-libcpp filename buffers could weaken idempotency.
- `try_to_locate_new_include_insertion_point` scans ordinary line maps only up to the diagnostic map to avoid suggesting insertions after the diagnostic; macro/preprocessed line-map behavior is a visible complexity.
- `cb_get_source_date_epoch` reports invalid environment values through compiler diagnostics and returns `-1`, so callers must handle both missing and invalid values as no deterministic timestamp.
- `feature_map` has no duplicate recovery beyond a checking assertion in `c_common_register_feature`; duplicate feature registration is treated as an internal consistency problem.

## Unresolved Cross-Chunk References

- Start of `get_atomic_generic_size` is outside this chunk and defines the atomic builtin arity/output masks used by the first lines here.
- The implementations of speculation-safe builtin resolution and sync builtin parameter/return resolution are outside this chunk and are required to fully understand `resolve_overloaded_builtin`.
- Definitions of `has_feature_table`, `hf_feature_info`, sanitizer feature flags, and language-specific feature registration are outside this chunk.
- Type predicates and helper APIs such as `compatible_types_for_indirection_note_p`, `valid_constant_size_p`, `c_common_mark_addressable_vec`, `typedef_variant_p`, `types_used_by_var_decl_insert`, and `c_fully_fold` are externally defined.
- The generated `gt-c-family-c-common.h` is included after the chunk's declarations and must be inspected separately to see GC root registration effects for `tree_vector_cache`, `added_includes`, and other GTY-managed data.
