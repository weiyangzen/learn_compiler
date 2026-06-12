# Chunk Research: chunk_a83a8d151ef7_0001

Source: `sources/gcc/gcc/fortran/trans-expr.cc`
Line range: 1-8332

## Scope

This chunk contains the first half of the Fortran expression translation implementation. It starts with the file setup and covers character length helpers, scalar-to-descriptor conversion, coarray token/image-index helpers, much of the CLASS/polymorphism support, scalar expression and variable conversion, string operations, procedure/function value conversion, interface mapping, copy-in/copy-out array argument handling, CFI descriptor bridging for `bind(c)`, dummy `VALUE`/`NULL()` handling, and the first large portion of `gfc_conv_procedure_call`. The chunk ends inside `gfc_conv_procedure_call`, just after derived/class allocatable component cleanup setup and before the rest of argument checking/call construction.

## APIs And Helpers

Public or externally visible helpers in this chunk include:

- `gfc_get_character_len_in_bytes`, plus private `gfc_get_character_len`, compute character array element counts and byte lengths from GCC `tree` array types.
- `gfc_conv_scalar_to_descriptor`, with private `get_scalar_to_descriptor_type`, wraps a scalar address in a rank-0 descriptor for assumed-rank and CLASS/derived argument paths.
- `gfc_get_ultimate_alloc_ptr_comps_caf_token`, `gfc_get_tree_for_caf_expr`, `gfc_get_caf_token_offset`, and `gfc_caf_get_image_index`, locate coarray descriptors/tokens and compute coindexed image indices.
- CLASS/VTAB accessors: `gfc_class_set_static_fields`, `gfc_class_data_get`, `gfc_class_vptr_get`, `gfc_class_len_get`, generated `gfc_class_vtab_*_get` and `gfc_vptr_*_get`, plus size accessors.
- CLASS conversion/copy helpers: `gfc_find_and_cut_at_last_class_ref`, `gfc_reset_vptr`, `gfc_class_set_vptr`, `gfc_reset_len`, `gfc_get_class_from_gfc_expr`, `gfc_get_class_from_expr`, `gfc_get_vptr_from_expr`, `gfc_class_array_data_assign`, `gfc_conv_derived_to_class`, `gfc_conv_intrinsic_to_class`, `gfc_conv_class_to_class`, and `gfc_copy_class_to_class`.
- Initialization/assignment helpers: `gfc_trans_class_init_assign` and private `gfc_trans_class_array_init_assign`, `trans_scalar_class_assign`, and `realloc_lhs_warning`.
- Expression state helpers: `gfc_init_se`, `gfc_advance_se_ss_chain`, `gfc_make_safe_expr`, `gfc_conv_expr_present`, `gfc_conv_missing_dummy`, `gfc_get_expr_charlen`, `gfc_maybe_dereference_var`.
- Character/string conversion helpers: `gfc_conv_string_length`, private `gfc_conv_substring`, `gfc_conv_string_tmp`, `gfc_string_to_single_character`, `gfc_build_compare_string`.
- Interface mapping APIs: `gfc_init_interface_mapping`, `gfc_free_interface_mapping`, `gfc_add_interface_mapping`, `gfc_apply_interface_mapping`, with recursive static helpers for character lengths, references, constructors, intrinsics, and function formal-to-actual mapping.
- Procedure argument conversion helpers: `gfc_conv_subref_array_arg`, `gfc_conv_gfc_desc_to_cfi_desc`, private `conv_arglist_function`, `expr_may_alias_variables`, `set_dtype_for_unallocated`, `conv_cond_temp`, `conv_dummy_value`, and `conv_null_actual`.
- `gfc_conv_procedure_call` begins at line 6925 and is still active at the chunk boundary.

Private expression operators in this chunk include unary conversion, power expansion via `gfc_conv_powi`, constant integer/unsigned power optimization, concatenation, binary operation conversion, conditional expression conversion, component/inquiry conversion, procedure pointer component extraction, and function-value selection including OpenMP/OpenACC builtin substitutions.

## Control Flow

The early file establishes a translation pattern based on `gfc_se`: callers initialize an expression state, translate subexpressions into `se->expr`, and accumulate side-effect ordering in `se->pre`, `se->post`, and `se->finalblock`. Parent `gfc_se` instances share scalarization chains through `gfc_copy_se_loopvars` and `gfc_advance_se_ss_chain`.

CLASS support is organized around small tree accessors and larger conversion routines. `gfc_class_data_get`, `gfc_class_vptr_get`, and `gfc_class_len_get` hide the physical field layout. Higher-level routines create temporary class containers, set `_data`, `_vptr`, and `_len`, and optionally schedule copyback. Derived-to-class and intrinsic-to-class conversion branch on scalar versus array, assumed-rank versus known rank, optional dummy presence, coarray descriptors, vector subscripts, and unlimited polymorphic length handling.

Variable conversion flows through `gfc_conv_variable`. It either uses an existing scalarization descriptor from `se->ss` or obtains the symbol backend decl, handles fake result decls for functions/entries, applies Fortran implicit dereferencing via `gfc_maybe_dereference_var`, then walks refs in order. Ref handling dispatches to array refs, component refs including parent-extension components, substrings, and inquiry refs. At the end, `se->want_pointer` turns the converted value into the address/pointer form expected by callers.

Expression operators use recursive conversion of operands. Most binary operators map to GCC tree codes directly; character comparisons are routed through `gfc_build_compare_string`; power has extensive special cases for constant exponents, powers of two, integer kind fallback, unsigned exponent handling, and runtime library/builtin calls. Conditional expressions separately translate pre/post blocks for each arm and wrap them in `COND_EXPR`s before forming the value expression.

Interface mapping constructs fake symbols for actual arguments so specification expressions from explicit interfaces can be evaluated in the caller context. `gfc_add_interface_mapping` captures actual values, descriptorless array views, character lengths, and array bounds. Recursive application rewrites dummy references in expressions, constructors, array/substr refs, and selected intrinsics such as `LEN`, `LEN_TRIM`, `SIZE`, `LBOUND`, and `UBOUND`.

`gfc_conv_subref_array_arg` implements copy-in/copy-out for component subarray actuals and noncontiguous arguments. It builds a temporary descriptor, scalarizes the input copy, optionally scalarizes a writeback loop, handles `INTENT`, optional-present checks, contiguous fast paths, pointer-formal lower-bound/offset normalization, and g77 descriptorless calling conventions.

`gfc_conv_gfc_desc_to_cfi_desc` bridges gfortran descriptors to `CFI_cdesc_t` for `bind(c)` dummy arguments. It creates a CFI descriptor, sets version/rank/type/attribute/base address/element length/dimensions, guards optional arguments, handles pointer/allocatable `INTENT(OUT)`, and emits post-call updates from CFI state back into the gfortran descriptor.

`gfc_conv_procedure_call` is the largest control-flow hub in this chunk. It initializes argument vectors and interface mapping, detects type-bound procedure components and elemental procedures, handles previously scalarized function results, scans for allocatable `INTENT(OUT)` arguments that force early evaluation, then iterates actual/formal pairs. The visible part handles missing/alternate arguments, `NULL()` actuals, derived-to-class, intrinsic-to-unlimited-polymorphic, elemental scalarization, scalar versus array argument dispatch, `VALUE` dummies, CFI descriptors, Cray pointer cases, `%VAL/%LOC/%REF`, class scalar coarrays, class-to-class conversions, deallocation for allocatable `INTENT(OUT)`, assumed-rank descriptor adjustments, optional dummy substitution, interface mapping, and cleanup for allocatable components of derived/class temporaries.

## State And Data Dependencies

Primary mutable state is carried through `gfc_se`: `expr`, `string_length`, `pre`, `post`, `finalblock`, `ss`, `loop`, `parent`, `want_pointer`, `descriptor_only`, `force_tmp`, `force_no_tmp`, `class_vptr`, `class_container`, and `want_coarray`. Correctness depends on preserving ordering between pre-call setup, call evaluation, post-call copyback/deallocation, and finalization.

Symbol and type attributes drive most branches. Important fields include `dummy`, `optional`, `value`, `pointer`, `allocatable`, `target`, `intent`, `dimension`, `codimension`, `contiguous`, `proc_pointer`, `class_pointer`, `is_bind_c`, `elemental`, `always_explicit`, `entry`, `function`, `result`, `temporary`, `cray_pointer`, and `cray_pointee`. CLASS paths repeatedly inspect `CLASS_DATA(...)`, `UNLIMITED_POLY(...)`, `GFC_CLASS_TYPE_P`, and descriptor properties.

Descriptor state is manipulated directly through descriptor accessors for data pointer, dtype, span, rank, lbound/ubound/stride, offset, elem_len, token, and corank bounds. Assumed-rank, assumed-size, coarray, allocatable, pointer, CFI, and class-array descriptors all have special-case state transitions.

Interface mapping owns linked lists of fake symbol mappings and copied character length nodes. `gfc_free_interface_mapping` frees copied expressions/symbols and resets formals on fake symbols; consumers must not keep stale pointers after freeing.

Memory/finalization state is staged in multiple statement blocks: `post`, `clobbers`, `dealloc_blk`, `parmse.post`, `parmse.finalblock`, scalarizer loop post blocks, and CFI post-call blocks. The chunk deliberately avoids freeing allocatable components when aliasing could exist, using `expr_may_alias_variables`.

## Dependencies

This chunk depends heavily on GCC middle-end tree APIs (`fold_build*`, `build_call_expr_loc`, `build_fold_indirect_ref_loc`, `TREE_TYPE`, `TREE_CODE`, `CONSTRUCTOR_APPEND_ELT`, builtin decls) and gfortran frontend structures (`gfc_expr`, `gfc_symbol`, `gfc_ref`, `gfc_component`, `gfc_typespec`, `gfc_array_spec`, `gfc_actual_arglist`, `gfc_formal_arglist`, `gfc_ss`, `gfc_loopinfo`).

Major local module dependencies are declared through included headers: `trans.h`, `trans-types.h`, `trans-array.h`, `trans-const.h`, `trans-stmt.h`, `dependency.h`, `constructor.h`, `arith.h`, and `gfortran.h`. Cross-file APIs visible here include array scalarization/conversion (`gfc_walk_expr`, `gfc_conv_array_ref`, `gfc_conv_expr_descriptor`, `gfc_conv_array_parameter`, `gfc_conv_loop_setup`, `gfc_trans_scalarizing_loops`), assignment/finalization/deallocation (`gfc_trans_scalar_assign`, `gfc_deallocate_*`, `gfc_finalize_tree_expr`), symbol/type construction (`gfc_get_symbol_decl`, `gfc_get_derived_type`, `gfc_typenode_for_spec`), runtime checks, coarray library functions, and OpenMP/OpenACC builtins.

Runtime/library dependencies include gfortran string comparison/concatenation functions, math power routines, unsigned power routines, CFI descriptor constants and accessors, CAF runtime declarations, `malloc`/`free`, `memcpy`, and `memcmp`.

## Risks And Edge Cases

The highest risk area is `gfc_conv_procedure_call`, because it combines optional argument semantics, scalarization, CLASS wrapping, descriptor selection, `VALUE`, `bind(c)`, deallocation, finalization, and copyback. Small ordering changes can create double evaluation, use-after-free, leaks, or nonconforming optional argument behavior.

CLASS and unlimited polymorphic handling is fragile. `_data`, `_vptr`, and `_len` must remain synchronized across temporary class containers, array descriptors, scalar coarrays, copyback, and finalization. Several branches use `VIEW_CONVERT_EXPR` or field-by-field copying because unlimited polymorphic containers have a different layout.

Descriptor rank/bounds correctness is a recurring risk. Assumed-rank scalar wrapping, assumed-size last-dimension `ubound = -1`, vector-subscript one-based descriptor shifts, CFI dimension lower bounds, and coarray corank copying all depend on subtle descriptor invariants.

Optional dummy handling has many special cases. Presence can be represented by a hidden argument, a non-null dummy pointer, class `_data`, descriptor data, or a scalar `VALUE` hidden boolean. The code often guards setup or post blocks with `gfc_conv_expr_present`; missing a guard can dereference an absent actual.

Cleanup order is delicate. The code avoids freeing aliases for variables and some array constructors, but derived/class temporaries with allocatable components are still cleaned up through several different paths. The visible chunk includes safeguards for function results, parenthesized variables, polymorphic array expression items, and scalar results outside loops.

CFI descriptor conversion has multiple TODO/FIXME-style uncertainties for `BT_ASSUMED`, `BT_VOID`, `BT_CLASS` with assumed type, and unknown/unsupported cases. Type/kind encoding and elem_len handling are especially sensitive for assumed-type and character arguments.

Coarray paths reject unlimited polymorphic coindexed access in some cases and assume coarray component refs are reachable through scalar components. CAF token/offset calculation contains special handling for derived coarrays with allocatable components and rewrites refs to full array refs for base offset calculation.

Power and string optimizations are correctness-sensitive. Constant power expansion must preserve Fortran integer and unsigned overflow semantics, negative exponent behavior, and kind conversions. String comparison optimization relies on precise literal length and trailing blank rules.

## Unresolved Cross-Chunk References

`gfc_conv_procedure_call` continues past line 8332. The remainder is needed to understand runtime pointer checks, argument vector final assembly, interface mapping completion, function result handling, call expression construction, alternate return handling, post/final/deallocation block placement, and cleanup of `mapping`.

Core expression entry points such as `gfc_conv_expr`, `gfc_conv_expr_val`, `gfc_conv_expr_reference`, `gfc_conv_expr_lhs`, later assignment helpers, and structure/initializer translation are outside this chunk. This chunk calls them often but does not contain their definitions within the requested range.

Array descriptor/scalarizer implementations are external to this slice, especially `gfc_conv_expr_descriptor`, `gfc_conv_array_parameter`, `gfc_conv_array_ref`, `gfc_get_temp_ss`, `gfc_trans_scalarizing_loops`, and descriptor field accessors. The local logic assumes their descriptor and loop invariants.

Finalization and deallocation helpers are referenced but not defined here, including `gfc_deallocate_with_status`, `gfc_deallocate_scalar_with_status`, `gfc_deallocate_alloc_comp`, `gfc_deallocate_alloc_comp_no_caf`, `gfc_deallocate_pdt_comp`, and `gfc_finalize_tree_expr`.

CLASS type construction and vtab discovery depend on other files: `gfc_find_derived_vtab`, `gfc_find_vtab`, `gfc_get_derived_type`, `gfc_add_*_component`, `gfc_is_class_array_ref`, and related class/array predicates.

Procedure call semantics for the visible argument conversions cannot be fully validated without the later part of `gfc_conv_procedure_call` and the downstream assignment/finalization code that consumes its generated pre/post/final blocks.
