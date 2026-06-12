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

