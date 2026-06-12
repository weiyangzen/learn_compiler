# Research: sources/gcc/gcc/fortran/trans-expr.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a83a8d151ef7_0001: lines 1-8332
- chunk_2e7c262de78e_0002: lines 8333-13881

## Synthesized Findings

### chunk_a83a8d151ef7_0001 lines 1-8332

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


### chunk_2e7c262de78e_0002 lines 8333-13881

# Chunk Research: chunk_2e7c262de78e_0002

Source: `sources/gcc/gcc/fortran/trans-expr.cc`
Line range: 8333-13881

## Scope

This chunk begins inside the later part of procedure-call lowering, then covers string copying, statement/function expression conversion, initializer and structure-constructor lowering, the public scalar expression entry points, pointer assignment, scalar assignment, array-function assignment optimizations, automatic reallocation helpers, and the top-level assignment dispatcher. The opening function body is incomplete in this range; the visible code is the tail of `gfc_conv_procedure_call`.

## APIs and Entry Points

- Visible tail of `gfc_conv_procedure_call`: completes actual argument checking and hidden argument assembly, emits the call, handles by-reference results, character lengths, allocatable and finalizable results, f2c result conversion, builtin updates, and post-call cleanup/finalization.
- `gfc_trans_string_copy`: public helper that lowers Fortran character assignment/copy semantics with truncation or blank padding.
- `gfc_conv_initializer`: public static-initializer builder for scalar, array, pointer, procedure-pointer, character, derived, class, ISO C binding, and zero initializer cases.
- `gfc_trans_structure_assign` and `gfc_conv_structure`: derived/class/union constructor assignment and constructor expression lowering, including static constructor mode and runtime temporary mode.
- `gfc_conv_expr`, `gfc_conv_expr_lhs`, `gfc_conv_expr_val`, `gfc_conv_expr_type`, `gfc_conv_expr_reference`: expression-conversion entry points for scalar values, assignment LHSs, converted values, and by-reference actuals.
- `gfc_trans_pointer_assign` and `gfc_trans_pointer_assignment`: pointer-assignment lowering for scalar pointers, array pointers, bounds/rank remapping, class pointer results, deferred character length pointers, and coarray token propagation.
- `gfc_trans_scalar_assign`: central scalar assignment helper for character copying, derived-type deep copy/finalization/deallocation, class assignment fallback, coarray association cases, and ordinary scalar modification.
- `gfc_trans_assignment`, `gfc_trans_init_assign`, `gfc_trans_assign`: top-level assignment dispatchers, with fast paths for array function results, zero fill, whole-array copy, and constant array constructor copy before falling back to scalarizer-based assignment.
- `gfc_simple_for_loop`: small public utility to emit a label/goto loop around a supplied body.

## Internal Helpers

- `fill_with_spaces`: emits `memset` for single-byte character elements or a generated loop for wider character kinds.
- `gfc_conv_statement_function`: evaluates statement-function actuals into temporaries, shadows dummy symbols, converts the saved expression, adjusts character result length, then restores symbols.
- `gfc_conv_function_expr`: routes intrinsic calls, IEEE arithmetic module calls, statement functions, and ordinary procedure calls.
- `is_zero_initializer_p`: recognizes scalar numeric/logical positive-zero constants that can be lowered as empty constructors or bulk zeroing.
- `gfc_conv_array_constructor_expr`: asserts scalarizer state for array constructors and converts a temporary array reference.
- `gfc_trans_subarray_assign`, `gfc_trans_alloc_subarray_assign`, `alloc_scalar_allocatable_subcomponent`, `gfc_trans_subcomponent_assign`: implement component assignment for structure constructors, including allocatable arrays/scalars, pointers, deferred characters, CLASS metadata, unions, nested constructors, and deep-copy cases.
- `gfc_conv_union_initializer`: adds union whole-zero and map-specific static constructor elements.
- `gfc_conv_substring_expr`: builds constant string trees and applies substring refs.
- `trans_get_upoly_len`, `trans_class_vptr_len_assignment`, `trans_class_pointer_fcn`, `trans_class_assignment`: manage polymorphic `_vptr`, unlimited-polymorphic `_len`, vtab copy calls, and class allocation/reallocation.
- `trans_caf_token_assign`: propagates or nullifies coarray tokens for pointer-component assignments in caf-lib mode.
- `arrayfunc_assign_needs_temporary`, `realloc_lhs_loop_for_fcn_call`, `fcncall_realloc_result`, `gfc_trans_arrayfunc_assign`: decide and implement direct array-function assignment into the LHS descriptor when safe.
- `gfc_trans_zero_assign`, `gfc_build_memcpy_call`, `gfc_trans_array_copy`, `gfc_trans_array_constructor_copy`, `copyable_array_p`: bulk assignment optimizations using empty constructors, `memset`, or `memcpy`.
- `gfc_expr_is_variable`, `is_scalar_reallocatable_lhs`, `alloc_scalar_allocatable_for_assignment`, `strip_parentheses`, `is_runtime_conformable`, `is_assoc_assign`: classification helpers for deep-copy decisions, automatic reallocation, self-assignment, expression conformance, and associate-target assignments.

## Control Flow

The visible procedure-call tail first finishes per-actual processing. It rejects unallocated allocatable, disassociated pointer, and disassociated procedure-pointer actuals when the dummy does not accept that state, except for the Fortran 2008 optional-dummy allowance. It then adds hidden deferred character length arguments, ISO C binding exceptions, unlimited polymorphic exceptions, coarray token/offset arguments, and the actual argument expression itself.

After all actuals are collected, the call path determines the result typespec, computes character result lengths, decides whether the result is passed by reference, creates array or character temporaries when needed, adds hidden result arguments, appends normal, optional-present, string-length, coarray, and custom appended arguments, resolves the function address, emits `build_call_vec`, and then normalizes the result. Post-call flow handles builtins, allocatable scalar result cleanup, pointer-result dereference when a pointer is not desired, f2c real conversion, by-reference result expression setup, result descriptor checks, saved class descriptors, transformational function allocatable-component copies, and finalization.

Expression conversion is dispatched by `gfc_conv_expr`. It first consumes scalarizer-provided scalar/reference values, normalizes ISO C binding `C_PTR`/`C_FUNPTR` special expressions, fixes class refs, then switches on `expr_type`. Function expressions flow through `gfc_conv_function_expr`, structure constructors through `gfc_conv_structure`, array constructors through the scalarizer temporary path, and finalization blocks are appended for constructors where the current standard mode requires or warns about it.

Structure constructor lowering splits into static and runtime modes. Runtime mode allocates a temporary and assigns each component through `gfc_trans_structure_assign`; static mode builds a GCC `CONSTRUCTOR` vector. Per-component assignment has many exits: pointer descriptors are copied or nulled, allocatable arrays are duplicated, nonallocatable arrays scalarize element assignment, scalar allocatable components allocate storage before copy, union constructors optionally zero the whole union and then initialize a map, deferred characters allocate/copy length-dependent storage, nested constructors recurse, and ordinary scalars fall back to `gfc_trans_scalar_assign`.

Pointer assignment first classifies scalar versus array pointer with `gfc_walk_expr`. Scalar pointer assignments convert both sides with `want_pointer`, repair proc-pointer dummy indirection, update class metadata when needed, check fixed character length compatibility, update deferred character lengths, assign the address/data pointer, and propagate caf tokens. Array pointer assignments build or reuse descriptors, reject remapping to `NULL`, support bounds remapping and rank remapping, set dtype/data/span/offset/bounds/stride fields, check remap target size under bounds checking, update deferred character length storage, and perform character length checks.

Ordinary assignment enters `gfc_trans_assignment`. It attempts fast paths in order: direct array-function assignment, whole-array zero assignment, whole-array copy, and constant constructor copy. Fallback enters `gfc_trans_assignment_1`, which sets reallocation flags, walks/scalarizes LHS and RHS, resolves dependencies and worksharing, evaluates RHS before LHS-sensitive deallocation/finalization points, handles polymorphic/class assignment, emits scalar assignment in the scalarized body, copies temporary results back when dependency resolution required a temp, appends automatic reallocation, and performs PDT component allocation after initialization.

## State and Data Structures

- `gfc_se` carries expression trees plus `pre`, `post`, `finalblock`, `string_length`, scalarizer state, and flags such as `want_pointer`, `direct_byref`, `descriptor_only`, `want_coarray`, and `data_not_needed`.
- `stmtblock_t` is the sequencing primitive. This chunk carefully decides whether side effects go into outer blocks, loop pre/post blocks, scalarized body blocks, LHS pre/post blocks, RHS pre/post blocks, or finalization blocks.
- `gfc_ss` and `gfc_loopinfo` drive scalarization. Assignment code marks SS chains used, initializes loop bounds/start/stride, supports loop reversal, handles temporary SS chains for dependency resolution, and coordinates OpenMP worksharing flags.
- GCC `tree` descriptors are mutated through descriptor accessors for data, dtype, span, elem_len, rank, token, bounds, strides, offset, and class data/vptr/len fields.
- Character length state is tracked through `se->string_length`, `gfc_charlen` backend declarations, deferred-length component fields, and hidden string arguments.
- Polymorphic state is tracked through vtab symbols, `_vptr`, `_len`, `_data`, saved descriptors in `GFC_DECL_SAVED_DESCRIPTOR`, and vptr copy function pointers.
- Coarray state is conditional on `flag_coarray`, especially `GFC_FCOARRAY_LIB`, and uses caf tokens, offsets, descriptor tokens, and caf registration calls.
- A file-scope `static stmtblock_t *final_block` is used while converting PDT structure constructors so allocatable-component finalization/freeing can be routed to the enclosing expression finalization block.
- Global option flags such as `flag_realloc_lhs`, `flag_f2c`, `flag_openmp_allocators`, `gfc_option.rtcheck`, `gfc_option.allow_std`, `ompws_flags`, and `flag_coarray` materially change emitted code.

## Dependencies

This chunk depends on expression/type metadata APIs from the Fortran frontend: `gfc_expr_attr`, `gfc_sym_get_dummy_args`, `gfc_fix_class_refs`, `gfc_find_and_cut_at_last_class_ref`, `gfc_find_vtab`, `CLASS_DATA`, `UNLIMITED_POLY`, `IS_PDT`, `IS_CLASS_PDT`, `gfc_may_be_finalized`, `gfc_assignment_finalizer_call`, `gfc_is_class_array_function`, `gfc_is_alloc_class_scalar_function`, `gfc_check_dependency`, and related symbol/ref walkers.

It also depends heavily on trans-array and descriptor helpers such as `gfc_walk_expr`, `gfc_get_scalar_ss`, `gfc_get_array_ss`, `gfc_conv_expr_descriptor`, `gfc_conv_array_parameter`, `gfc_conv_tmp_array_ref`, `gfc_conv_ss_startstride`, `gfc_conv_loop_setup`, `gfc_trans_scalarizing_loops`, `gfc_alloc_allocatable_for_assignment`, descriptor field accessors, and shape/bounds helpers.

Runtime and allocation dependencies include `gfc_trans_runtime_check`, `gfc_call_free`, `gfc_allocate_using_malloc`, `gfc_allocate_allocatable`, `gfc_duplicate_allocatable`, `gfc_deallocate_with_status`, `gfc_copy_alloc_comp`, `gfc_deallocate_alloc_comp`, `gfc_nullify_alloc_comp`, `gfc_deallocate_pdt_comp`, `gfc_allocate_pdt_comp`, `gfc_omp_call_is_alloc`, and `gfc_omp_call_add_alloc`.

GCC middle-end dependencies include `tree`, `fold_build*`, `build_call_expr_loc`, `build_call_vec`, `build_constructor`, `CONSTRUCTOR_APPEND_ELT`, `build_decl`, `pushdecl`, `TREE_TYPE`, `TREE_CODE`, `TYPE_SIZE_UNIT`, builtin declarations for `memset`, `memmove`, `memcpy`, `malloc`, `calloc`, `realloc`, and label/goto/loop tree construction.

## Risks and Fragile Areas

- The chunk begins in the middle of `gfc_conv_procedure_call`; correctness depends on earlier setup of `arglist`, `stringargs`, `optionalargs`, `append_args`, `mapping`, `dealloc_blk`, `clobbers`, `fsym`, `attr`, `parmse`, `comp`, `sym`, `se`, `info`, `base_object`, and result metadata.
- Ordering of `pre`, `post`, `finalblock`, and loop blocks is critical. Many comments explicitly guard against repeated evaluation, premature finalization, or deallocation before RHS evaluation.
- Character assignment is sensitive to length evaluation, kind byte width, direct scalar assignment shortcuts, zero-length destinations, and deferred-length reallocation. Wrong block placement can allocate with stale length.
- Polymorphic assignment and pointer assignment are high risk because `_vptr`, `_len`, `_data`, saved descriptors, class function results, unlimited polymorphic character lengths, and vptr copy calls must stay consistent.
- Coarray token propagation is conditional and partially duplicated across call lowering, pointer assignment, scalar assignment, and structure construction. Token/offset mistakes can produce runtime library mismatches.
- Automatic reallocation has multiple distinct implementations: array LHS scalarizer reallocation, scalar allocatable reallocation, intrinsic function result descriptor substitution, and class reallocation. Their shape and self-assignment guards are subtle.
- Deep-copy logic for allocatable components is deliberately asymmetric. It treats variables, constructors, scalar-to-array assignments, function results, and dependency-resolved temporaries differently to avoid descriptor aliasing and use-after-free.
- `trans_get_upoly_len` mutates and then trims expression refs after calling `gfc_add_len_component`; ref ownership and restoration are fragile if callers reuse the same `gfc_expr`.
- The rank-remapping code contains expression-resolution calls on remap bounds and manual descriptor offset/stride arithmetic. Off-by-one or unresolved assumed-rank behavior can surface here.
- The static `final_block` pointer is global mutable state inside this translation unit and relies on disciplined set/reset around `gfc_conv_structure`; nested or exceptional paths would be risky.
- `gfc_conv_expr` mutates ISO C binding expression types in place for `C_PTR`/`C_FUNPTR` handling; callers must tolerate the altered `expr_type` or `ts`.

## Unresolved Cross-Chunk References

- The start of `gfc_conv_procedure_call` is before line 8333. Earlier argument preparation, interface mapping setup, dummy/actual iteration, `has_alternate_specifier`, and local variable declarations are not visible here.
- Callees used throughout this chunk are defined elsewhere or in other chunks, especially conversion routines for constants, variables, operations, conditionals, intrinsics, arrays, descriptors, OpenMP allocation tracking, coarrays, finalization, PDT allocation, and dependency analysis.
- The definition and invariants of `gfc_se`, `gfc_ss`, `gfc_loopinfo`, descriptor layout macros, class layout macros, and caf token fields are outside this chunk.
- The public callers of `gfc_trans_assignment`, `gfc_trans_pointer_assignment`, `gfc_conv_expr`, and `gfc_conv_initializer` are outside this range, so this chunk alone does not show all required preconditions.
- Several comments reference standard rules, PR 84615, TODO caf-mode fixes, and library behavior for transformational intrinsics; the actual resolver checks and runtime library contracts are outside this chunk.

