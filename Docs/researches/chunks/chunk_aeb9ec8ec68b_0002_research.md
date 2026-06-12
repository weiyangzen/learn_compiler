# Chunk Research: chunk_aeb9ec8ec68b_0002

Source: `sources/gcc/gcc/tree.h`
Line range: 6588-7216

## Scope

This chunk is the closing portion of `tree.h`.  It completes the inline tree-to-wide-int adapter layer that starts earlier in the file, declares and defines small helpers for tree integer constants, type/layout predicates, built-in function classification, source/warning metadata, function multiversion attributes, and tree unsharing.  The file ends with the `GCC_TREE_H` include guard close.

## APIs

- `wi::to_widest(const_tree)`, `wi::to_offset(const_tree)`, `wi::to_wide(const_tree)`, and `wi::to_wide(const_tree, unsigned int)` expose `INTEGER_CST` trees as wide-int views or converted `wide_int` values.  `to_widest` and `to_offset` return extended tree-backed references for approximate infinite-precision or offset arithmetic; `to_wide` returns a precision-preserving `storage_ref`, and the two-argument overload extends/truncates with `TYPE_SIGN`.
- `wi::extended_tree<N>` and `wi::unextended_tree` member functions provide the `generic_wide_int` storage interface: `get_precision`, `get_val`, `get_len`, and construction from `const_tree`.
- `poly_int_cst_value`, `wi::to_poly_widest`, `wi::to_poly_offset`, and `wi::to_poly_wide` adapt either `INTEGER_CST` or `POLY_INT_CST` trees to `poly_int` wide-int references.
- `wi::ints_for<...>::zero` specializations return a tree-backed zero constant using `build_zero_cst(TREE_TYPE(x.get_tree()))`.
- `wi::fits_to_boolean_p`, `wi::fits_to_tree_p`, `wi::min_value(const_tree)`, `wi::max_value(const_tree)`, and optional `wi::from_mpz` declarations provide type-fit and range helpers for tree types.
- `tree_int_cst_lt`, `tree_int_cst_le`, and `tree_int_cst_compare` compare `INTEGER_CST` trees after sign/precision extension via `wi::to_widest`.
- Backend/front-end boundary declarations include `set_decl_rtl`, `complete_ctor_at_level_p`, `get_inner_reference`, `build_personality_function`, `set_block`, GC/PCH hooks for `tree` and `tree_raw_data`, type/argument predicates, source range setters, warning control functions, function multiversion helpers, and unsharing helpers.
- `int_bit_position` returns a `FIELD_DECL` bit offset as `HOST_WIDE_INT`.
- `type_with_alias_set_p`, `desired_pro_or_demotion_p`, and `type_has_mode_precision_p` are inline type predicates for alias analysis, promotion/demotion choices, and precision/mode consistency.
- `builtin_structptr_type` is a small descriptor with references to `tree` slots and a name string, with an extern fixed-size table `builtin_structptr_types[6]`.
- `built_in_function_equal_p`, overloaded `fndecl_built_in_p`, and `fndecl_builtin_alloc_p` provide built-in `FUNCTION_DECL` classification helpers.
- `op_location_t` packages operator location and combined expression location, while preserving implicit conversion to `location_t`.
- `no_warning` and `all_warnings` define default warning option sentinels used by warning suppression APIs.

## Control Flow

- Wide-int adapters have simple view-construction flow: scalar `INTEGER_CST` paths return `t` where the return type has a converting constructor, except `wi::to_wide(const_tree)` which explicitly builds a `wi::storage_ref` from `TREE_INT_CST_ELT`, `TREE_INT_CST_NUNITS`, and `TYPE_PRECISION`.
- `wi::extended_tree<N>::get_len` branches on the requested output precision.  `ADDR_MAX_PRECISION` uses `TREE_INT_CST_EXT_NUNITS` if it fits within `OFFSET_INT_ELTS`, otherwise falls back to `TREE_INT_CST_NUNITS`; precisions at least `WIDEST_INT_MAX_PRECISION` use the extended unit count; all other `N` values are treated as unreachable.
- Poly-int adapters branch on `POLY_INT_CST_P(t)`.  Polynomial constants allocate a local `poly_int` result and copy every coefficient with `POLY_INT_CST_COEFF`; scalar constants fall back to returning `t`.
- `wi::fits_to_tree_p` first special-cases `BOOLEAN_TYPE`, then compares the value with either its zero-extended or sign-extended form at `TYPE_PRECISION(type)`.
- Built-in predicates layer checks: base `fndecl_built_in_p` tests `DECL_BUILT_IN_CLASS != NOT_BUILT_IN`; class/name overloads refine by class and `DECL_UNCHECKED_FUNCTION_CODE` or `DECL_FUNCTION_CODE`; `fndecl_builtin_alloc_p` additionally applies `ALLOCA_FUNCTION_CODE_P`.
- `type_with_alias_set_p` rejects function/method types, accepts complete types, accepts incomplete arrays with complete element type, and rejects the rest.
- `desired_pro_or_demotion_p` allows conversions to a precision no wider than `word_mode`, otherwise only narrowing or same-precision conversions.

## State

- The wide-int adapters are mostly zero-copy views over existing tree integer storage.  Their state is the referenced `const_tree` and the underlying `TREE_INT_CST_ELT` buffer; callers must not assume independent storage.
- `wi::extended_tree<N>` stores `m_t` and asserts in checking builds that `TYPE_PRECISION(TREE_TYPE(t)) <= N`.
- Polynomial conversion functions build temporary `poly_int` objects but return const reference-like wrapper typedefs; correctness depends on the `generic_wide_int`/`poly_int` return types copying the tree-backed coefficient wrappers rather than exposing dead stack storage.
- `int_n_trees_t` contains runtime-initialized signed and unsigned type nodes, and extern arrays `int_n_enabled_p` and `int_n_trees` expose target-specific `_BitInt`/extended integer availability.
- Warning suppression state is external to this header: declarations operate on per-location or per-tree warning specs keyed by `location_t` or expression trees.  `no_warning` is a no-op option and `all_warnings` maps to `N_OPTS`.
- `op_location_t` stores two `location_t` values: `m_operator_loc` may be `UNKNOWN_LOCATION` when only the combined location is known.

## Dependencies

- Heavy dependence on earlier `tree.h` macros and types: `tree`, `const_tree`, `TREE_TYPE`, `TYPE_PRECISION`, `TYPE_SIGN`, `TYPE_UNSIGNED`, `TREE_CODE`, `BOOLEAN_TYPE`, `INTEGER_CST` storage macros, `POLY_INT_CST_P`, `POLY_INT_CST_COEFF`, `DECL_*` accessors, `COMPLETE_TYPE_P`, `TYPE_MODE`, and `EXPR_P`-related declarations.
- Wide-int and poly-int machinery comes from GCC support headers: `generic_wide_int`, `wide_int`, `wi::storage_ref`, `wide_int::from`, `known_eq`, `sext`, `zext`, `poly_int`, `poly_int_traits`, `NUM_POLY_INT_COEFFS`, `ADDR_MAX_PRECISION`, `OFFSET_INT_ELTS`, and `WIDEST_INT_MAX_PRECISION`.
- Target/machine abstractions include `HOST_WIDE_INT`, `BITS_PER_UNIT`, `LOG2_BITS_PER_UNIT`, `machine_mode`, `GET_MODE_PRECISION`, `word_mode`, `rtx`, and `NUM_INT_N_ENTS`.
- Declaration-only APIs depend on implementations in other translation units, especially `tree.cc` for function versioning and unsharing, `gcc-diagnostic-spec.cc`/warning-control code for warning specs, `expr.cc` for inner references, and generated GTY/PCH support for GC traversal.
- Function multiversion helpers depend on `string_slice`, `auto_vec`, target hooks such as `TARGET_CHECK_TARGET_CLONE_VERSION`, and target attributes `target`, `target_version`, and `target_clones`.

## Risks and Edge Cases

- `to_widest` and `to_offset` deliberately approximate infinite precision using fixed maximum precisions.  Addition/subtraction are documented as safe for realistic counts, but multiplication of the largest constants may overflow the chosen representation.
- Overflow checks after `to_widest` are relative to `widest_int`, not to the source tree type.  Callers that need typed modulo arithmetic must use `to_wide`.
- `to_offset` assumes the input tree represents an offset-sized bit/byte count.  Applying it outside the documented range risks incorrect length selection or assertion failures elsewhere.
- `wi::extended_tree<N>::get_len` has no generic fallback; unsupported `N` values reach `gcc_unreachable`.  New adapter precisions must be integrated with the existing `ADDR_MAX_PRECISION`/`WIDEST_INT_MAX_PRECISION` cases.
- `int_bit_position` converts to signed host width with `.to_shwi()`.  The comment states the result must be representable as `HOST_WIDE_INT`; callers must establish that precondition.
- `fndecl_built_in_p` helpers assume the node is a `FUNCTION_DECL`.  The unchecked code overload uses `DECL_UNCHECKED_FUNCTION_CODE`, while the variadic normal-built-in overload uses `DECL_FUNCTION_CODE`, so callers must select the overload that matches the expected built-in class.
- Boolean fit logic intentionally allows only `0` and `+1` for unsigned booleans or `0` and `-1` for signed booleans, even if a non-standard boolean type has wider precision.
- Warning suppression functions reject reserved locations in their implementations; callers passing reserved `location_t` values can trigger checking assertions.
- `op_location_t` silently converts to `location_t` using only `m_combined_loc`, so APIs accepting plain `location_t` lose operator-specific location information.

## Unresolved Cross-Chunk References

- The beginning of the `wi::to_widest` comment and the declarations of `wi::unextended_tree`, `wi::extended_tree`, type aliases such as `tree_to_widest_ref`, and `widest2_int_cst` are in the preceding chunk around lines 6478-6587.
- The macros `DECL_UNCHECKED_FUNCTION_CODE` and `ALLOCA_FUNCTION_CODE_P` are defined earlier around lines 2979-2990 and are only consumed here.
- Implementations for most extern declarations are outside this chunk, including `get_target_version`, `get_clone_versions`, `disjoint_version_decls`, `diagnose_versioned_decls`, `unshare_expr`, `unshare_expr_without_location`, and `copy_if_shared` in `tree.cc`.
- Warning spec storage and behavior for `warning_suppressed_at`, `suppress_warning_at`, `put_warning_spec_at`, and related functions are implemented outside this header, with this chunk only fixing the public contract and default arguments.
- The comment notes misplaced declarations that belong in `builtins.h`, `expr.h`, and `emit-rtl.h`; consumers should expect cross-module coupling between front ends and back-end declarations until that split is resolved.
