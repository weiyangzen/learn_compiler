# Chunk Research: chunk_b1262693d0c0_0002

Source: `sources/gcc/gcc/fortran/trans-array.cc`
Line range: 8765-13402

## Scope

This chunk covers the tail of `gfc_conv_expr_descriptor`, array-size and actual-argument conversion helpers, allocatable/deferred array support, recursive derived-type component allocation/deallocation/copying, parameterized derived type support, automatic reallocation on assignment, and the expression-walking entry points that build scalarization chains. It starts in the middle of coarray section descriptor construction and ends at `gfc_walk_expr`.

## APIs

- `gfc_tree_array_size` computes array element counts from explicit array types or descriptors, including assumed-rank and assumed-size sentinel handling.
- `array_parameter_size` multiplies `gfc_tree_array_size` by the descriptor element size for descriptorless argument-size reporting.
- `is_pointer` identifies variable expressions whose symbol is a data or procedure pointer.
- `gfc_conv_array_parameter` converts array actual arguments for calls, choosing direct data pointers, descriptors, class descriptor assignment, optional guards, contiguous handling, pack/unpack temporaries, and size reporting.
- `gfc_full_array_size` returns the full element count from descriptor upper/lower bounds and stride, using runtime rank for assumed-rank descriptors.
- `duplicate_allocatable`, `gfc_duplicate_allocatable`, `gfc_copy_allocatable_data`, `gfc_duplicate_allocatable_nocopy`, and `duplicate_allocatable_coarray` allocate/copy allocatable data or descriptors, with coarray library registration when needed.
- `caf_enabled`, `caf_in_coarray`, and `gfc_caf_is_dealloc_only` decode `GFC_STRUCTURE_CAF_MODE_*` bitmasks.
- `get_copy_helper_function_type`, `get_copy_helper_pointer_type`, and `generate_element_copy_wrapper` build runtime element-copy wrappers for recursive allocatable array components.
- `structure_alloc_comps` is the central recursive dispatcher for derived-type component operations: deallocate, nullify, copy, copy-only, CAF reassignment, PDT allocation/deallocation/checking, and coarray broadcast.
- Public wrappers around `structure_alloc_comps` include `gfc_nullify_alloc_comp`, `gfc_deallocate_alloc_comp`, `gfc_bcast_alloc_comp`, `gfc_deallocate_alloc_comp_no_caf`, `gfc_reassign_alloc_comp_caf`, `gfc_copy_alloc_comp`, `gfc_copy_alloc_comp_no_fini`, `gfc_copy_only_alloc_comp`, `gfc_allocate_pdt_comp`, `gfc_deallocate_pdt_comp`, and `gfc_check_pdt_dummy`.
- `get_std_lbound`, `gfc_is_reallocatable_lhs`, `concat_str_length`, `update_reallocated_descriptor`, and `gfc_alloc_allocatable_for_assignment` implement allocation/reallocation-on-assignment support.
- `gfc_trans_class_array` initializes class array TKR/dtype information.
- `gfc_trans_deferred_array` emits entry initialization and exit cleanup for deferred, pointer, allocatable, assumed-rank, finalized, or allocatable-component variables.
- Expression walkers include `gfc_walk_variable_expr`, `gfc_walk_array_ref`, `gfc_walk_op_expr`, `gfc_walk_conditional_expr`, `gfc_reverse_ss`, `gfc_get_proc_ifc_for_expr`, `gfc_get_intrinsic_for_expr`, `arg_evaluated_for_scalarization`, `gfc_walk_elemental_function_args`, `gfc_walk_function_expr`, `gfc_walk_array_constructor`, `gfc_walk_subexpr`, and `gfc_walk_expr`.

## Control Flow

- The opening block finishes creating a section descriptor for an array or coarray. It adjusts section lower bounds to one for non-full references, creates or reuses a descriptor, stores character length, span, dtype, bounds, strides, offsets, data pointer, and coarray token, then attaches class saved-descriptor metadata when needed.
- `gfc_conv_array_parameter` first classifies the argument as full array, contiguous section, constructor, function result, optional dummy, allocatable, class, or descriptorless `g77` argument. Fast paths return direct data pointers when packing is unnecessary. Slower paths build descriptors, possibly shift lower bounds, assign class array data, and then pack/unpack through runtime helpers or inline packing.
- Packing control flow emits warnings and optional runtime checks, stores the packed pointer into either `se->expr` or the descriptor data field, creates alternate descriptors for transposed dimensions or assumed-rank arguments, and schedules post-call copy-back/free logic only when the temporary was actually used and the dummy is not `INTENT(IN)` or a read-only parameter.
- `structure_alloc_comps` first normalizes pointer/reference inputs, then handles arrays by scalarizing over elements and recursively applying the requested purpose. Scalar derived-type handling iterates components and dispatches by purpose.
- Deallocation paths call finalizers where appropriate, avoid pointer/procedure-pointer components, handle recursive same-type allocatable components specially, deregister CAF tokens when required, and reset class vptr/len fields after class allocatable deallocation.
- Nullification paths clear allocatable/class data pointers, reset class vptrs, zero deferred string length fields, and register derived-type coarray components with the coarray library in register-only mode.
- Copy paths skip pointer components, copy PDT components, handle allocatable class components by copying vptr/len and allocating data, use guarded deep-copy code through `duplicate_allocatable`, and route recursive allocatable arrays of the same derived type through `_gfortran_cfi_deep_copy_array` with a generated element-copy wrapper.
- PDT paths set kind/len fields from `pdt_param_list`, allocate parameterized strings and explicit parameterized arrays, copy array initializers, recurse into nested PDT components, free PDT backing storage, and emit runtime LEN-parameter checks for dummy arguments.
- `gfc_alloc_allocatable_for_assignment` validates the left-hand side, finds lhs/rhs scalarization records, computes old and new element sizes, compares allocation state, shape, and element length, updates descriptor bounds/strides/offset/span/dtype/class metadata, then emits malloc/realloc or CAF deregister/register code and refreshes scalarizer descriptor fields.
- The expression-walking tail builds `gfc_ss` chains by finding array references, scalar subscripts, vector subscripts, array constructors, elemental function arguments, and array-returning functions. Scalar-only expressions pass through unchanged; mixed scalar/array operators get scalar SS entries added for loop evaluation.

## State and Data

- The conversion state is carried mainly in `gfc_se` fields such as `expr`, `pre`, `post`, `string_length`, `want_pointer`, `want_coarray`, `direct_byref`, `byref_noassign`, `data_not_needed`, `unlimited_polymorphic`, and `class_container`.
- Descriptor manipulation uses GCC trees for data, dtype, rank, span, token, offset, lbound, ubound, and stride fields through `gfc_conv_descriptor_*` helpers.
- Scalarization state uses `gfc_ss`, `gfc_ss_info`, `gfc_loopinfo`, `gfc_array_info`, loop dimensions, `loop.from`, `loop.to`, `loop.temp_ss`, `loop.pre`, and `loop.post`.
- Derived-type component traversal depends on global/static state: `pdt_param_list`, `generating_copy_helper`, and `seen_derived_types`.
- Component behavior is driven by `gfc_component` and `symbol_attribute` flags: `allocatable`, `pointer`, `proc_pointer`, `dimension`, `codimension`, `caf_token`, `class_pointer`, `pdt_array`, `pdt_string`, `pdt_kind`, `pdt_len`, and derived-type `alloc_comp`, `pdt_type`, and `coarray_comp`.
- Runtime and compiler flags affect code generation: `flag_coarray`, `flag_inline_arg_packing`, `warn_array_temporaries`, `gfc_option.rtcheck`, `flag_realloc_lhs`, and `flag_openmp_allocators`.

## Dependencies

- The beginning of `gfc_conv_expr_descriptor` is outside this chunk and sets up `ss`, `ss_info`, `info`, `need_tmp`, full-array shortcuts, temporary creation, and loop setup consumed by the opening lines here.
- This chunk depends heavily on descriptor, scalarizer, class, coarray, finalization, PDT, OpenMP allocator, and runtime-library declarations from other Fortran frontend files, especially `trans.h`, `trans-decl.cc`, class helpers, finalization helpers, and CAF helpers.
- Runtime calls include array packing/unpacking, class packing/unpacking, CAF register/deregister/broadcast/allocation, malloc/realloc/free/GOMP allocator routines, memcpy, and `_gfortran_cfi_deep_copy_array`.
- Expression walking calls out to helpers defined elsewhere, including `gfc_get_array_ss`, `gfc_get_scalar_ss`, `gfc_walk_intrinsic_function`, `gfc_is_class_array_function`, `gfc_get_proc_ptr_comp`, and scalarization-chain allocation/free helpers.
- Correct behavior depends on frontend semantic flags and normalized expression/reference trees, including `gfc_fix_class_refs`, `gfc_full_array_ref_p`, `gfc_is_simply_contiguous`, `gfc_ref_needs_temporary_p`, `gfc_get_full_arrayspec_from_expr`, and `gfc_expr_attr`.

## Risks and Edge Cases

- The section descriptor tail is sensitive to lower-bound normalization, element dimensions versus range dimensions, transposed dimensions, coarray codimensions, descriptorless arrays, and deferred-length character spans. A mismatch can produce wrong data pointers or descriptor offsets.
- Optional dummy arguments require guarding both descriptor setup and temporary packing paths with presence checks; missing a guard could evaluate absent descriptor fields.
- Packing/unpacking must not copy back for `INTENT(IN)` or read-only parameter arrays, and must restore descriptor data for contiguous dummy arguments after the call.
- Assumed-rank and assumed-size arrays use dynamic rank and an ubound `-1` sentinel. Size calculations and temporary descriptor rebuilding must preserve that convention.
- Recursive derived types are explicitly tracked with `seen_derived_types`; same-type allocatable arrays use a generated wrapper and runtime deep-copy helper to avoid compile-time infinite recursion. The wrapper generation temporarily clears and restores tracking state and avoids GGC collection during finalization.
- Coarray component deallocation, nullification, copying, and reassignment have separate token and deregistration/register-only paths. Incorrect `caf_mode` bits can leak registrations, deregister too much, or mishandle ultimate component coarrays.
- PDT support mutates parameter expression lists and hidden length fields while allocating/deallocating backing storage; nested PDTs and explicit parameterized arrays depend on correct substitution through `pdt_param_list`.
- Reallocation-on-assignment combines descriptor mutation, old-component deallocation, class vptr/len updates, deferred character length updates, coarray re-registration, and scalarizer field refresh. Ordering matters because scalarizer expressions can reference the descriptor being reallocated.
- `gfc_trans_deferred_array` deliberately avoids wholesale nulling for static derived types with default initializers and allocatable components. Cleanup skips saved, main-program, pointer, artificial, result, and some finalized cases.
- Expression walking builds chains in reverse and later reverses them. Incorrect chain maintenance around mixed scalar/array operators, optional elemental arguments, vector subscripts, or full-array interface mapping can break scalarization order.

## Unresolved Cross-Chunk References

- Lines before 8765 contain the start of `gfc_conv_expr_descriptor`; the exact setup for `loop`, `info`, `desc`, `need_tmp`, and `ss` must be read there for complete descriptor-conversion behavior.
- Runtime helper declarations and signatures for packing, CAF operations, and `_gfortran_cfi_deep_copy_array` are declared in `trans.h` and built in `trans-decl.cc`, outside this chunk.
- The final behavior of intrinsic-function walking is delegated to `gfc_walk_intrinsic_function`, which is outside this line range.
- Many class and finalization helpers, such as `gfc_add_comp_finalizer_call`, `gfc_copy_class_to_class`, `gfc_reset_vptr`, `gfc_find_vtab`, and `gfc_deallocate_with_status`, are defined outside this slice.
- The callers that install `gfc_trans_deferred_array`, `gfc_alloc_allocatable_for_assignment`, and the expression-walking APIs into broader statement/function translation are outside this chunk.
