# Research: sources/gcc/gcc/tree.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bea4b6d955e8_0001: lines 1-9368
- chunk_f66e7ddb2234_0002: lines 9369-16714

## Synthesized Findings

### chunk_bea4b6d955e8_0001 lines 1-9368

# Chunk Research: chunk_bea4b6d955e8_0001

Source path: `sources/gcc/gcc/tree.cc`  
Line range: 1-9368

## Scope

This chunk is the first 9,368 lines of GCC's language-independent tree node implementation. It covers global tree metadata tables, GC-managed caches, node allocation/copying/freeing, constant and vector construction, constructor/list utilities, expression construction and stabilization, type qualifier/variant/canonicalization logic, pointer/reference/function/array/complex type builders, integer/real constant predicates, context/callee helpers, tree memory statistics, file-scope symbol naming, and the beginning of tree-checking diagnostics.

## APIs and Entry Points

- Tree code metadata:
  - `tree_code_name[]`, `tree_code_class_strings[]`, `tree_node_kind_names[]`.
  - `tree_node_structure_for_code`, `tree_node_structure`, `initialize_tree_contains_struct`.
  - `user_omp_clause_code_name` maps internal OpenMP/OpenACC clause encodings to diagnostic-facing names.
- Initialization and global state:
  - `init_ttree` creates the type, integer constant, poly-int constant, option, debug-expression, and value-expression hash tables; initializes temporary option nodes; populates `tree_contains_struct`; calls `lang_hooks.init_ts`.
  - Global tree/type state includes `global_trees`, `integer_types`, `int_n_enabled_p`, `int_n_trees`, `next_decl_uid`, `next_type_uid`, `next_debug_decl_uid`.
- GC/cache marking and tree maps:
  - `gt_value_expr_mark`, `gt_value_expr_mark_1`, `gt_value_expr_mark_2` preserve `DECL_VALUE_EXPR` dependencies during GGC cache clearing.
  - `tree_map_base_eq`, `tree_map_base_hash`, `tree_map_base_marked_p`, `tree_map_hash`, `tree_decl_map_hash`.
  - `decl_debug_expr_lookup/insert`, `decl_value_expr_lookup/insert`, `decl_debug_args_lookup/insert`.
- Declaration and symbol metadata:
  - `generate_internal_label`, `prefix_for_internal_label`.
  - `decl_assembler_name`, `overwrite_decl_assembler_name`, `assign_assembler_name_if_needed`.
  - `decl_comdat_group`, `decl_comdat_group_id`, `decl_section_name`, `set_decl_section_name`.
  - `decl_tls_model`, `set_decl_tls_model`.
  - `decl_init_priority_lookup/insert`, `decl_fini_priority_lookup/insert`.
- Allocation and copying:
  - `tree_code_size`, `tree_size`, `make_node`, `free_node`, `copy_node`, `copy_list`, `allocate_decl_uid`.
  - Variable-sized constructors: `make_int_cst`, `make_tree_vec`, `grow_tree_vec`, `make_vector`, `make_tree_binfo`.
- Constant construction and interning:
  - Integer/poly-int: `build_int_cst`, `build_int_cstu`, `build_int_cst_type`, `double_int_to_tree`, `force_fit_type`, `wide_int_to_tree`, `build_poly_int_cst`, `cache_integer_cst`, `build_low_bits_mask`, `build_replicated_int_cst`.
  - Floating/fixed/string/complex: `build_fixed`, `build_real`, `build_real_truncate`, `real_value_from_int_cst`, `build_real_from_int_cst`, `build_real_from_wide`, `build_string`, `build_complex`, `build_complex_inf`.
  - Common constants: `build_one_cst`, `build_each_one_cst`, `build_minus_one_cst`, `build_all_ones_cst`, `build_zero_cst`, `sign_mask_for`.
- Vector and constructor builders:
  - `build_vector_from_ctor`, `build_vector_from_val`, `build_uniform_cst`, `build_vec_series`, `build_index_vector`, `build_vector_a_then_b`.
  - `build_constructor`, `build_constructor_single`, `build_constructor_from_list`, `build_constructor_from_vec`, `build_constructor_va`, `build_clobber`, `ctor_to_vec`.
  - `recompute_constructor_flags`, `verify_constructor_flags`.
- Constant predicates and conversions:
  - `zerop`, `integer_zerop`, `integer_onep`, `integer_each_onep`, `integer_all_onesp`, `integer_minus_onep`, `integer_pow2p`, `integer_nonzerop`, `integer_truep`.
  - `fixed_zerop`, `real_zerop`, `real_onep`, `real_minus_onep`, `real_maybe_zerop`, `really_constant_p`.
  - `tree_log2`, `tree_floor_log2`, `tree_ctz`, `ptrdiff_tree_p`, `tree_to_poly_int64`, `tree_to_poly_uint64`.
  - `tree_int_cst_equal`, `tree_fits_shwi_p`, `tree_fits_uhwi_p`, `tree_fits_poly_int64_p`, `tree_fits_poly_uint64_p`, `tree_fits_sanitize_code_type_p`, `tree_to_shwi`, `tree_to_uhwi`, `tree_to_sanitize_code_type`, `tree_int_cst_sign_bit`, `tree_int_cst_sgn`, `tree_int_cst_min_precision`, `simple_cst_equal`, `compare_tree_int`, `valid_constant_size_p`.
- List, chain, and field helpers:
  - `value_member`, `purpose_member`, `vec_member`, `chain_index`, `chain_member`, `list_length`, `first_field`, `last_field`, `chainon`, `tree_last`, `nreverse`, `build_tree_list`, `build_tree_list_vec`, `tree_cons`.
- Size, array, address, and invariant helpers:
  - `size_in_bytes_loc`, `int_size_in_bytes`, `max_int_size_in_bytes`, `bit_position`, `byte_position`, `int_byte_position`.
  - `array_type_nelts_minus_one`, `array_type_nelts_top`.
  - `staticp`, `decl_address_invariant_p`, `decl_address_ip_invariant_p`, `address_invariant_p`, `tree_invariant_p`, `save_expr`, `skip_simple_arithmetic`, `skip_simple_constant_arithmetic`.
- Placeholder and reference rewriting:
  - `contains_placeholder_p`, `type_contains_placeholder_p`, `find_placeholder_in_expr`, `substitute_in_expr`, `substitute_placeholder_in_expr`.
  - `stabilize_reference`, backed by `stabilize_reference_1`.
- Expression and decl constructors:
  - `recompute_tree_invariant_for_addr_expr`.
  - `build0`, `build1`, `build2`, `build3`, `build4`, `build5`, `build_nt`, `build_nt_call_vec`.
  - `build_simple_mem_ref_loc`, `mem_ref_offset`, `build_invariant_address`.
  - `build_decl`, `build_debug_expr_decl`, `build_fn_decl`, `build_translation_unit_decl`, `build_block`.
  - `protected_set_expr_location`, `protected_set_expr_location_if_unset`.
- Type construction and canonicalization:
  - Qualifiers and variants: `get_qualified_type`, `build_qualified_type`, `build_aligned_type`, `build_distinct_type_copy`, `build_variant_type_copy`.
  - Type equivalence/hash: `check_lang_type`, `check_base_type`, `check_qualified_type`, `type_hash_canon_hash`, `type_cache_hasher::equal`, `type_hash_canon`, `type_list_equal`.
  - Pointer/reference: `build_pointer_type_for_mode`, `build_pointer_type`, `build_reference_type_for_mode`, `build_reference_type`.
  - Integers and ranges: `build_nonstandard_integer_type`, `build_nonstandard_boolean_type`, `build_bitint_type`, `build_range_type`, `build_nonshared_range_type`, `build_index_type`, `subrange_type_for_debug_p`.
  - Arrays/functions/methods: `build_array_type_1`, `build_array_type`, `build_nonshared_array_type`, `build_array_type_nelts`, `build_function_type`, `build_function_type_list`, `build_varargs_function_type_list`, `build_function_type_array`, `build_varargs_function_type_array`, `build_method_type_directly`, `build_method_type`.
  - Other derived types: `build_offset_type`, `build_complex_type`, `excess_precision_type`.
  - Narrowing and fit checks: `get_unwidened`, `get_narrower`, `int_fits_type_p`, `get_type_static_bounds`.
  - Variable-sized type detection: `auto_var_p`, `auto_var_in_fn_p`, `variably_modified_type_p`.
- Context/call helpers:
  - `get_containing_scope`, `get_ultimate_context`, `decl_function_context`, `decl_type_context`.
  - `get_callee_fndecl`, `get_call_combined_fn`, with builtin compatibility validation in `tree_builtin_call_types_compatible_p`.
- Statistics, names, and diagnostics:
  - `dump_tree_statistics`, `print_type_hash_statistics`, `print_debug_expr_statistics`, `print_value_expr_statistics`.
  - `crc32_unsigned_n`, `crc32_string`, `clean_symbol_name`, `make_anon_name`, `get_file_function_name`.
  - Under `ENABLE_TREE_CHECKING`: `tree_check_failed`, `tree_not_check_failed`, `tree_class_check_failed`, `tree_range_check_failed`, `tree_not_class_check_failed`, `omp_clause_check_failed`, `omp_clause_range_check_failed`.

## Control Flow

The chunk starts with static metadata and cache declarations, then defines GGC marking support for value-expression maps before `init_ttree` wires the core hash tables and tree-structure containment matrix. Most public routines are low-level helpers rather than one top-level algorithm, but several important flows recur:

- Node creation flows through `make_node` for fixed-size nodes or specialized allocators for variable-sized nodes. `make_node` sets `TREE_CODE`, statistics, declaration UIDs/source locations, type UIDs/canonical fields, default type attributes, constant flags, statement side effects, and option-node payload allocations.
- Constant creation normalizes values to type precision, then reuses per-type small-value caches or global GGC hash tables. Overflow-sensitive construction deliberately bypasses sharing by building fresh nodes and setting `TREE_OVERFLOW`.
- Expression builders set operands and derive `TREE_SIDE_EFFECTS`, `TREE_READONLY`, `TREE_CONSTANT`, and volatility from operands. Special cases handle address invariance, division by zero, `MEM_REF`/`TARGET_MEM_REF`, call expressions, and statement nodes.
- Type builders construct a provisional type, set structural-equality/canonical information early enough for hashing, lay out the type, pass through `type_hash_canon`, and only then fill canonical backpointers for derived canonical types when needed.
- Placeholder substitution and reference stabilization recursively rebuild only changed subtrees. They preserve key flags such as `TREE_READONLY` and `TREE_THIS_NOTRAP`, and call folding helpers after substitutions.
- Declaration metadata accessors are mostly wrappers around cgraph/varpool/symtab nodes. Setters avoid creating symtab nodes when assigning default/null state but create them when non-default state must be recorded.
- Statistics reporting collects counts/sizes only when `GATHER_STATISTICS` is enabled and then delegates SSA/PHI/language-specific summaries to other subsystems.

## State and Data Structures

- Global caches:
  - `type_hash_table` interns canonical types.
  - `int_cst_hash_table` and `int_cst_node` intern larger integer constants.
  - `poly_int_cst_hash_table` interns polynomial integer constants.
  - `cl_option_hash_table`, `cl_optimization_node`, `cl_target_option_node` support option-node sharing.
  - `debug_expr_for_decl`, `value_expr_for_decl`, and lazily-created `debug_args_for_decl` store declaration debug/value mappings.
- Per-type caches:
  - `TYPE_CACHED_VALUES` stores small shared integer constants for pointers, booleans, integers, offsets, and bit-ints.
  - `TYPE_POINTER_TO` / `TYPE_REFERENCE_TO` chains cache pointer/reference variants by mode and aliasing behavior.
  - `TYPE_NEXT_VARIANT` chains store qualified/aligned/nonsemantic variants headed by `TYPE_MAIN_VARIANT`.
- UID counters:
  - `next_decl_uid`, `next_type_uid`, and `next_debug_decl_uid` assign unique identifiers; debug decls count downward.
- Statistics:
  - `tree_code_counts`, `tree_node_counts`, and `tree_node_sizes` are updated on allocation/free when enabled.
- OpenMP/OpenACC tables:
  - `omp_clause_num_ops` defines OMP clause operand counts; callers depend on it for `tree_size` and tree walking.
  - `omp_clause_code_name` and `user_omp_clause_code_name` feed diagnostics.
- Type caches:
  - `nonstandard_integer_type_cache`, `nonstandard_boolean_type_cache`, and `bitint_type_cache` memoize small precision integer/boolean/bit-int types.
- Translation-unit state:
  - `all_translation_units` accumulates `TRANSLATION_UNIT_DECL` nodes.
  - `anon_cnt` is saved for PCH and used by `make_anon_name`.

## Dependencies

- Core tree representation and macros from `tree.h`, `all-tree.def`, `treestruct.def`, and many `TREE_*`, `TYPE_*`, `DECL_*`, `OMP_CLAUSE_*`, `CALL_EXPR_*` accessors.
- GGC allocation and cache machinery: `ggc_alloc*`, `ggc_free`, `ggc_marked_p`, `GTY`, `hash_table`, `ggc_cache_ptr_hash`.
- Wide integer, polynomial integer, and hashing APIs: `wide_int`, `poly_wide_int`, `wi::*`, `inchash`.
- Folding/layout helpers: `fold`, `fold_build*`, `fold_convert`, `layout_type`, `layout_decl`, `bit_from_pos`, `byte_from_pos`.
- Target and language hooks: `targetm`, `targetm.addr_space.pointer_mode`, `targetm.set_default_type_attributes`, `targetm.c.excess_precision`, `lang_hooks.*`.
- Symbol table subsystems: `symtab_node`, `cgraph_node`, `varpool_node`.
- Builtin/internal function support: `fndecl_built_in_p`, `builtin_decl_explicit`, `combined_fn`, `as_combined_fn`, `CALL_EXPR_IFN`.
- Diagnostics and location APIs: `error`, `internal_error`, `input_location`, `DECL_SOURCE_LOCATION`, `LOCATION_FILE`, `trim_filename`.
- Runtime configuration and target constants: `param_integer_share_limit`, `flag_auto_profile`, `flag_excess_precision`, `in_lto_p`, type globals like `integer_type_node`, `sizetype`, `ptr_type_node`, `void_type_node`, `atomicQI_type_node`, floating/complex type nodes.

## Risks and Edge Cases

- Canonicalization depends on type fields being fully initialized and laid out before hash/equality comparison. Missing a field in `type_hash_canon_hash` or `type_cache_hasher::equal` can incorrectly merge or duplicate types.
- Shared constants must not be mutated. Several paths include checking assertions to detect clobbered shared integer constants, but overflow paths intentionally allocate unshared nodes.
- `TYPE_CACHED_VALUES` has overlapping uses for enum values and small integer constants; enum paths explicitly avoid the small-int cache.
- `tree_size` and `tree_code_size` must stay synchronized with tree node layout definitions and OMP operand counts. Incorrect sizes corrupt GGC allocation/statistics.
- `copy_node` performs shallow copies for many fields and selectively resets chains, UIDs, symtab links, debug/value expression flags, cached type values, and option-node payloads. New tree fields need review here.
- `free_node` has special cleanup for constructors, blocks, binfo vectors, and option payloads. Any new heap-backed embedded state needs matching cleanup.
- Placeholder substitution assumes restricted expression shapes and can leave unresolved `PLACEHOLDER_EXPR`s if no matching object/type is found.
- `skip_simple_arithmetic` warns in comments about potentially high compile-time complexity due to recursive invariant checks on large expressions.
- Address invariance and staticness rules are conservative and target/language sensitive; incorrect classification affects constant folding, address propagation, and code generation.
- `get_file_function_name` relies on sanitized filenames, global object names, CRCs, random seed values, and target label character rules; changes can affect linker-visible generated names.
- Checking diagnostics in this chunk are compiled only under `ENABLE_TREE_CHECKING`; non-checking builds rely on earlier invariants and assertions being unnecessary.

## Unresolved Cross-Chunk References

- The chunk ends inside the tree-checking diagnostics region. Later lines likely continue `treestruct.def` diagnostics and additional tree-check helpers.
- Many constructors and predicates declared/used here are implemented elsewhere, including `build_vl_exp`, `protected_set_expr_location_unshare`, `maybe_inline_call_in_expr`, `get_addr_base_and_unit_offset`, `build_fold_addr_expr`, `handled_component_p`, `tree_nop_conversion_p`, `useless_type_conversion_p`, `operand_equal_p`, and additional tree walking helpers.
- Basic global tree nodes and target-specific types are initialized outside this chunk, so the report cannot confirm initialization order for `integer_type_node`, `sizetype`, `void_type_node`, `atomic*` nodes, complex floating nodes, or pointer-sized modes.
- Language hooks provide critical semantics for type equality, tree sizes, identifiers, inlining, incomplete-type diagnostics, subrange bounds, and assembler names; their implementations are frontend-specific and outside this chunk.
- `layout_type`, `layout_decl`, alias set assignment, and later gimplification/RTL expansion consumers determine whether nodes built here are complete and valid for later compiler phases.
- Symtab, cgraph, varpool, builtin, SSA, PHI, and diagnostic subsystems are called but not defined in this chunk.


### chunk_f66e7ddb2234_0002 lines 9369-16714

# Chunk Research: chunk_f66e7ddb2234_0002

Source path: `sources/gcc/gcc/tree.cc`
Line range: 9369-16714

## Scope

This chunk covers the late half of GCC's central tree utility implementation.  It starts in the tail of the tree-checking diagnostics section, then builds common scalar/vector/fixed-point types and common builtins, implements vector constants and initializer predicates, constructs call/tree nodes, walks and annotates trees, verifies type/canonical-type invariants, reasons about flexible arrays and function multiversioning attributes, and finishes with tree unsharing plus `CHECKING_P` selftests.

## APIs and Responsibilities

Tree-checking diagnostics:

- `tree_contains_struct_check_failed`, `tree_int_cst_elt_check_failed`, `tree_vec_elt_check_failed`, `tree_operand_check_failed`, and `omp_clause_operand_check_failed` report internal tree invariant failures under `ENABLE_TREE_CHECKING`.
- These functions are diagnostic endpoints for macros defined elsewhere.  They depend on `internal_error`, `TREE_CODE`, `TREE_OPERAND_LENGTH`, `OMP_CLAUSE_CODE`, `omp_clause_num_ops`, and `trim_filename`.

Type and builtin construction:

- `make_vector_type`, `build_vector_type_for_mode`, `build_vector_type`, `build_truth_vector_type_for_mode`, `build_truth_vector_type_for`, and `build_opaque_vector_type` create canonical vector and mask/vector-boolean types.
- `make_or_reuse_type`, `make_or_reuse_fract_type`, `make_or_reuse_accum_type`, and `build_atomic_base` map target sizes and qualifiers to existing global type nodes where possible, otherwise allocate new type nodes.
- `build_common_tree_nodes` initializes global tree nodes such as integer, boolean, size, pointer, floating, decimal floating, complex, fixed-point, `va_list`, and SCEV marker nodes.
- `set_call_expr_flags`, `local_define_builtin`, and `build_common_builtin_nodes` build builtin declarations used by optimizers and middle-end lowering, including memory functions, alloca variants, EH helpers, nested-function helpers, unreachable/trap/abort builtins, complex arithmetic libfuncs, and internal functions.

Expression and vector utilities:

- `reconstruct_complex_type` rebuilds a pointer/reference/array/function/method/offset wrapper chain around a replacement bottom type.
- `vector_cst_int_elt` and `vector_cst_elt` decode compressed `VECTOR_CST` encodings, including duplicate and stepped pattern forms.
- `initializer_zerop`, `initializer_each_zero_or_onep`, `uniform_vector_p`, `ssa_uniform_vector_p`, `uniform_integer_cst_p`, `bitmask_inv_cst_vector_p`, and `single_nonzero_element` classify constants, constructors, vector splats, bitmask-inverse constants, and one-hot vector constants.
- `build_empty_stmt`, `build_omp_clause`, and `build_vl_exp` allocate common tree node shapes with the right code, operand count, location, and GC allocation accounting.

Call construction:

- `build_call_1` is the shared allocator for `CALL_EXPR`.
- Public builders include `build_call_valist`, `build_call`, `build_call_array_loc`, `build_call_vec`, `build_call_expr_loc_array`, `build_call_expr_loc_vec`, `build_call_expr_loc`, `build_call_expr`, `build_call_expr_internal_loc_array`, `build_call_expr_internal_loc`, `maybe_build_call_expr_loc`, `build_alloca_call_expr`, `builtin_decl_unreachable`, and `build_builtin_unreachable`.
- These all converge on filling `CALL_EXPR_ARG`, setting locations or `CALL_EXPR_IFN`, and then calling `process_call_operands`.

Type queries, conversions, and bounds:

- `needs_to_live_in_memory`, `int_cst_value`, `signed_or_unsigned_type_for`, `unsigned_type_for`, `signed_type_for`, `is_truth_type_for`, `truth_type_for`, `upper_bound_in_type`, `lower_bound_in_type`, `operand_equal_for_phi_arg_p`, and `num_ending_zeros` provide middle-end type/value utilities.
- `tree_nop_conversion_p`, `tree_strip_nop_conversions`, `tree_strip_sign_nop_conversions`, `strip_float_extensions`, `strip_invariant_refs`, and `strip_zero_offset_components` normalize expression forms while preserving address-space and signedness constraints.
- `element_mode`, `vector_type_mode`, `vector_element_bits`, and `vector_element_bits_tree` centralize mode/element-size handling for vector and complex types.

Tree traversal and locations:

- `walk_type_fields`, `walk_tree_1`, and `walk_tree_without_duplicates_1` implement preorder tree traversal, optional duplicate suppression, type-field traversal, tail-recursive traversal of common chains, and language-hook callbacks.
- `tree_block`, `tree_set_block`, `create_artificial_label`, `get_name`, `stdarg_p`, `prototype_p`, `block_nonartificial_location`, `tree_nonartificial_location`, `tree_inlined_location`, `set_block`, `set_source_range`, and `maybe_wrap_with_location` manage expression locations, blocks, location wrappers, labels, names, and function prototype/stdarg queries.
- `suppress_location_wrappers` is a global counter that disables wrapper creation while positive.

Optimization/target option nodes:

- `cl_option_hasher::hash` and `cl_option_hasher::equal` hash and compare `OPTIMIZATION_NODE` and `TARGET_OPTION_NODE` payloads.
- `build_optimization_node`, `build_target_option_node`, and `prepare_target_option_nodes_for_pch` cache option nodes and scrub target globals before PCH output.

Diagnostics, EH, devirtualization, and object layout:

- `block_ultimate_origin`, `lhd_gcc_personality`, `virtual_method_call_p`, `get_binfo_at_offset`, `warn_deprecated_use`, `error_unavailable_use`, `contains_bitfld_component_ref_p`, `block_may_fallthru`, `using_eh_for_cleanups`, `using_eh_for_cleanups_p`, `get_tree_code_name`, and `drop_tree_overflow` cover origin lookup, EH personality caching, C++ virtual-call recognition, BINFO lookup by offset, attribute diagnostics, control-flow fallthrough, cleanup-mode state, safe tree-code names, and overflow-flag cleanup.
- `get_base_address`, `array_ref_element_size`, `array_ref_low_bound`, `array_ref_up_bound`, `array_ref_flexible_size_p`, `component_ref_field_offset`, `component_ref_sam_type`, `component_ref_size`, `is_access_with_size_p`, and `get_ref_from_access_with_size` reason about memory references, array bounds, flexible/trailing array members, field offsets, and `.ACCESS_WITH_SIZE` internal calls.

Type verification and compatibility:

- `verify_type_variant`, `type_with_interoperable_signedness`, `gimple_canonical_types_compatible_p`, `verify_opaque_type`, and `verify_type` enforce relationships among `TYPE_MAIN_VARIANT`, `TYPE_CANONICAL`, fields, bounds, BINFOs, cached values, modes, ODR/TBAA compatibility, and opaque type size/alignment invariants.
- These routines emit detailed `error`/`debug_tree` diagnostics and terminate via `internal_error` when verification fails.

Range, attributes, ABI, and FMV:

- `get_range_pos_neg` classifies integral expressions as known nonnegative, known negative, or unknown using constants, widening conversions, SSA definitions, and range queries.
- `nonnull_arg_p` and `get_nonnull_args` interpret `nonnull` function attributes and implicit nonnull cases such as `this`, static chain, and references.
- `is_empty_type`, `default_is_empty_record`, `flexible_array_type_p`, `arg_int_size_in_bytes`, and `arg_size_in_bytes` implement ABI-facing empty-record and flexible-array queries.
- `get_typenode_from_name`, `builtin_structptr_types`, `max_object_size`, and `verify_type_context` provide named standard type lookup, builtin pointer placeholder metadata, object-size limit, and target type-context validation.
- `find_tree`, `valid_new_delete_pair_p`, `fndecl_dealloc_argno`, and `get_attr_nonstring_decl` support subtree lookup, C++ new/delete pairing, deallocation-argument discovery, and `nonstring` attribute propagation.
- `get_clone_attr_versions`, `get_clone_versions`, `get_target_version`, `disjoint_version_decls`, and `diagnose_versioned_decls` parse and compare `target`, `target_clones`, and `target_version` attributes for function multiversioning.

Unsharing, finalization, GTY, and selftests:

- `mostly_copy_tree_r`, `copy_if_shared_r`, `copy_if_shared`, `unshare_expr`, `prune_expr_location`, and `unshare_expr_without_location` implement the mark/copy/unmark style unsharing support used before gimplification.
- `tree_cc_finalize` clears nonstandard integer and bit-precision caches.
- `gt_ggc_mx` and two `gt_pch_nx` overloads mark and relocate `tree_raw_data` for GGC/PCH, including the invariant that PCH raw data points into a `STRING_CST` owner.
- Under `CHECKING_P`, namespace `selftest` defines tests for integer constants, identifiers, labels, vector constant pattern compression, location wrappers, predicates, and escaped strings, then exposes `tree_cc_tests`.

## Control Flow

Initialization flow is mostly linear and dependency ordered.  `build_common_tree_nodes` creates `error_mark_node`, initializes sizetypes, creates scalar integer and boolean nodes, selects `size_type_node` and `ptrdiff_type_node` from target macros, then creates derived pointer, floating, decimal, complex, fixed-point, `va_list`, and SCEV nodes.  `build_common_builtin_nodes` conditionally creates missing frontend-visible builtins, always creates internal/middle-end-only helpers, and ends by calling `init_internal_fns`.

Vector constant access has a compact decision tree.  Directly encoded elements are returned immediately.  Duplicate/fill encodings reuse final pattern elements.  Stepped encodings compute an element from the last two encoded values and convert the result back to the vector element type.

Tree walking is callback-driven.  `walk_tree_1` first handles null and duplicate suppression, invokes the caller callback, honors `walk_subtrees`, optionally lets the language hook intercept traversal, then dispatches by tree code.  Lists, vectors, vector constants, complex constants, OMP clauses, and expression operands use tail recursion on the final child to control recursion depth.

Flexible-array sizing flows from syntactic classification to base-object analysis.  `array_ref_flexible_size_p` detects whether a reference is at the end of a structure and whether an underlying declaration constrains the available storage.  `component_ref_size` builds on that classification, using initializers where possible and otherwise falling back to base object/type sizes or returning unknown.

Type verification is staged.  `verify_type` first checks opaque types specially, then validates main variant and canonical relationships, then checks code-specific union fields such as BINFO, type values, domains, fields, argument lists, cached values, and method base variants.  `gimple_canonical_types_compatible_p` recursively compares normalized type categories for TBAA and IL consistency.

Multiversioning comparison splits on target semantics.  When `TARGET_HAS_FMV_TARGET_ATTRIBUTE` is true, `disjoint_version_decls` compares sorted `target` attribute strings.  Otherwise it tokenizes `target_clones`/`target_version` attributes and asks the target hook whether individual version strings denote the same function version.

Unsharing walks a tree top-down with `TREE_VISITED`.  First visits mark nodes.  Later visits copy most expression nodes but deliberately avoid copying `SAVE_EXPR`, `TARGET_EXPR`, and `BIND_EXPR` themselves unless a visited-set payload permits safe one-time subtree traversal.

## State and Mutability

- This chunk initializes or mutates many global tree nodes: scalar type nodes, pointer type nodes, fixed-point nodes, floating and complex nodes, `va_list_type_node`, SCEV marker nodes, builtin declarations, and builtin name slots for complex libfuncs.
- Type canonicalization state is shared through `type_hash_canon`, `TYPE_CANONICAL`, `TYPE_MAIN_VARIANT`, `TYPE_NEXT_VARIANT`, and `TYPE_ALIAS_SET`.
- Option-node caching mutates `cl_optimization_node`, `cl_target_option_node`, and `cl_option_hash_table`.
- EH cleanup mode is held in `using_eh_for_cleanups_flag`; GCC personality decl caching is held in `gcc_eh_personality_decl`.
- Location handling mutates expression locations and uses global `line_table`; wrapper creation is gated by global `suppress_location_wrappers`.
- Traversal/unsharing mutates `TREE_VISITED`, rewrites tree pointers through `tree *tp`, and may copy nodes with `copy_tree_r`.
- Diagnostics depend on global compiler state such as `global_dc`, warning flags, `in_lto_p`, `cfun`, target hooks, sanitizer flags, and language hooks.
- PCH/GGC hooks mutate raw-data owner and pointer fields during relocation.

## Dependencies

- Core tree macros and structures: `TREE_CODE`, `TREE_TYPE`, `TYPE_*`, `DECL_*`, `CALL_EXPR_*`, `OMP_CLAUSE_*`, `BINFO_*`, `VECTOR_CST_*`, constructors, statement iterators, and location macros.
- Allocation/canonicalization: `make_node`, `build*` tree constructors, `layout_type`, `ggc_internal_alloc`, `ggc_alloc_cleared_tree_node_stat`, `type_hash_canon`, `copy_node`, `copy_tree_r`, and GTY-generated marking functions.
- Target and language hooks: `targetm`, `targetm_common`, `lang_hooks`, `targetm.vectorize.get_mask_mode`, `targetm.atomic_align_for_mode`, floating-mode hooks, FMV hooks, and type-context verification hooks.
- Wide integer and poly-int support: `wi::*`, `poly_int64`, `poly_uint64`, `offset_int`, `known_*`, `maybe_*`, `tree_to_poly_*`, and machine-mode helpers.
- GIMPLE/SSA and range analysis: `SSA_NAME_DEF_STMT`, `gimple_assign_*`, `get_range_query`, `int_range_max`, `cfun`, and direct/internal function support.
- Diagnostics and attributes: `warning`, `error`, `error_at`, `inform`, `auto_diagnostic_group`, `lookup_attribute`, `escaped_string`, and pretty-printer line wrapping.
- Sanitizer, EH, builtin, and internal function infrastructure: builtin decl tables, `sanitize_unreachable_fn`, `call_expr_flags`, `init_internal_fns`, and exception unwinder hooks.

## Risks and Edge Cases

- `build_common_tree_nodes` is order-sensitive; many later nodes depend on earlier globals like `sizetype`, `integer_type_node`, `void_type_node`, and pointer types being initialized.
- Vector type canonicalization can recurse through `TYPE_CANONICAL` of the element type and has special behavior for `in_lto_p`, structural equality, boolean vectors, target mask modes, and opaque variants.
- `initializer_zerop` intentionally treats negative zero floating values as nonzero for all-zero object representation purposes, and its string/MEM_REF handling has offset and `INT_MAX` limits.
- `vector_cst_elt` assumes stepped vector elements can be reconstructed as integer-like wide values; callers must avoid inappropriate element classes.
- `build_vl_exp` stores operand count directly in `exp.operands[0]` to avoid checked access before initialization.
- `walk_tree_1` can be sensitive to cycles, duplicate suppression, and language hooks.  Type recursion handling has special cases for mutually recursive pointer types.
- `tree_nop_conversion_p` deliberately refuses to strip address-space-changing pointer conversions even when sizes/modes match.
- `array_ref_flexible_size_p` and `component_ref_size` are conservative around flexible arrays, commons, extern definitions, casts to different object types, multidimensional arrays, zero-sized element types, and placeholder/poly-int sizes.
- `verify_type` is intentionally stricter in some places and deliberately lax in others because front ends, Ada, Fortran, Java remnants, templates, and LTO can build non-uniform variants.
- `get_range_pos_neg` limits conversion chasing to 30 steps and returns unknown for many non-SSA or unavailable-range cases.
- `valid_new_delete_pair_p` uses Itanium-mangled-name pattern matching and returns uncertain for templates or names outside known encodings.
- `diagnose_versioned_decls` has a likely typo-shaped condition checking `!old_target_attr.is_valid ()` twice when testing whether neither decl is annotated; cross-check with adjacent chunks or upstream before changing behavior.
- Unsharing intentionally does not copy `SAVE_EXPR`, `TARGET_EXPR`, or `BIND_EXPR` nodes blindly because doing so can change single-evaluation semantics.
- The PCH raw-data relocation hook assumes `RAW_DATA_OWNER` is a `STRING_CST` and that the raw pointer lies inside it.

## Unresolved Cross-Chunk References

- The first visible lines are the end of a preceding tree-check diagnostic helper, so the full context for the immediately previous `internal_error` call is in the prior chunk.
- Many constructors and predicates called here are defined earlier in `tree.cc` or in headers, including integer/tree constant builders, type builders, `copy_tree_r`, `process_call_operands`, `build_personality_function`, `expr_last`, `call_expr_flags`, `sanitize_unreachable_fn`, and type-hash helpers.
- `build_common_tree_nodes` relies on global type-node declarations and target macros defined outside this chunk, such as `CHAR_TYPE_SIZE`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `NUM_INT_N_ENTS`, fixed-point size macros, and floating-mode availability.
- Builtin IDs, internal function IDs, `built_in_names`, and builtin declaration tables are defined elsewhere; this chunk only fills or queries them.
- `walk_tree_1` invokes language-hook traversal and fallthrough decisions that are supplied by front ends outside this file.
- Type compatibility depends on helpers outside the slice, including `tree_code_for_canonical_type_merging`, `type_with_alias_set_p`, `canonical_type_used_p`, `odr_type_p`, `odr_based_tbaa_p`, `gimple_compare_field_offset`, and `variably_modified_type_p`.
- Flexible-array analysis uses layout helpers such as `last_field`, `DECL_NOT_FLEXARRAY`, `get_addr_base_and_unit_offset`, `byte_position`, and `array_type_nelts_minus_one`, whose definitions are outside this chunk.
- Function multiversioning behavior is target-defined through `targetm.check_target_clone_version` and `targetm.target_option.same_function_versions`.
- The selftest namespace uses test macros and tree predicate implementations from outside this range; `tree_cc_tests` is the local aggregator but registration/call sites are elsewhere.


