# Research: sources/gcc/gcc/fortran/trans-array.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_75efa57c6a0d_0001: lines 1-8764
- chunk_b1262693d0c0_0002: lines 8765-13402

## Synthesized Findings

### chunk_75efa57c6a0d_0001 lines 1-8764

# Chunk Research: chunk_75efa57c6a0d_0001

Source path: `sources/gcc/gcc/fortran/trans-array.cc`
Line range: 1-8764

## Scope

This chunk covers the opening 8,764 lines of GCC Fortran's array translation implementation. It includes descriptor field accessors, scalarization-state allocation and loop setup, array temporary creation, array constructor lowering, scalarized indexing and bounds checks, dependency analysis for array assignments, array size and allocation descriptor initialization, static/automatic/dummy array setup, data-pointer offset calculation for subreferences, character length discovery for array expressions, coarray helpers, and the beginning of `gfc_conv_expr_descriptor`. The chunk ends in the middle of the section-descriptor construction path in `gfc_conv_expr_descriptor`.

## Major APIs and Responsibilities

Descriptor accessors:

- `gfc_get_cfi_desc_base_addr`, `gfc_get_cfi_desc_elem_len`, `gfc_get_cfi_desc_version`, `gfc_get_cfi_desc_rank`, `gfc_get_cfi_desc_type`, `gfc_get_cfi_desc_attribute`, `gfc_get_cfi_dim_lbound`, `gfc_get_cfi_dim_extent`, and `gfc_get_cfi_dim_sm` build `COMPONENT_REF`/array-ref trees for ISO C Binding CFI descriptors.
- `gfc_conv_descriptor_data_get/set`, `gfc_conv_descriptor_offset_get/set`, `gfc_conv_descriptor_dtype`, `gfc_conv_descriptor_span_get/set`, `gfc_conv_descriptor_rank`, `gfc_conv_descriptor_version`, `gfc_conv_descriptor_elem_len`, `gfc_conv_descriptor_attribute`, `gfc_conv_descriptor_type`, `gfc_get_descriptor_dimension`, `gfc_conv_descriptor_token`, and dimension subfield getters/setters are the canonical internal Fortran array descriptor access layer.
- `gfc_build_null_descriptor`, `gfc_conv_shift_descriptor_lbound`, and `gfc_get_descriptor_offsets_for_info` create descriptor initializers, retarget descriptor bounds while preserving offset semantics, and expose field offsets for debug/type-info consumers.

Scalarization state and loop APIs:

- `gfc_mark_ss_chain_used`, `gfc_free_ss_chain`, `gfc_free_ss`, `gfc_get_array_ss`, `gfc_get_temp_ss`, `gfc_get_scalar_ss`, `gfc_cleanup_loop`, and `gfc_add_ss_to_loop` manage `gfc_ss` chains, shared `gfc_ss_info`, nested scalarization loops, and loop ownership.
- `gfc_init_loopinfo`, `gfc_copy_loopinfo_to_se`, `gfc_conv_ss_startstride`, `gfc_conv_loop_setup`, `gfc_set_delta`, `gfc_start_scalarized_body`, `gfc_trans_scalarized_loop_boundary`, and `gfc_trans_scalarizing_loops` are the central scalarizer setup, preloop, body, and loop-emission pipeline.
- `gfc_conv_tmp_array_ref`, `gfc_conv_array_ref`, and `gfc_conv_scalarized_array_ref` consume the scalarizer state to build scalar element references.

Temporary and constructor APIs:

- `gfc_trans_allocate_array_storage` decides stack allocation vs heap allocation vs callee allocation vs `internal_pack`, fills descriptor data/offset, and emits cleanup.
- `gfc_trans_create_temp_array` creates a packed temporary descriptor, handles class temporaries and transformational class functions, derives extents from scalarizer loops, computes size and span, and delegates data allocation.
- `gfc_get_array_constructor_size`, `gfc_constant_array_constructor_p`, `gfc_build_constant_array_constructor`, `trans_constant_array_constructor`, `trans_array_constructor`, and its helper family lower array constructors either to static constants or dynamic temporaries with implied-do loops, realloc growth, character-length checks, and finalization blocks.

Allocation and bounds APIs:

- `gfc_conv_array_extent_dim`, `gfc_conv_descriptor_size`, `gfc_conv_descriptor_cosize`, and `gfc_array_init_size` compute extents, total element counts, descriptor bounds/strides/offsets, element size, and overflow flags.
- `gfc_array_allocate` drives ALLOCATE statement lowering for arrays/coarrays/OpenMP allocators, using `gfc_array_init_size`, descriptor update blocks, CAF allocation paths, malloc paths, and status/error handling.
- `gfc_trans_array_bounds`, `gfc_trans_array_cobounds`, `gfc_trans_auto_array_allocation`, `gfc_trans_g77_array`, and `gfc_trans_dummy_array_bias` initialize automatic arrays, legacy g77/no-descriptor arrays, dummy array bounds, optional dummy handling, and repacking/copy-back for dummy arrays.

Descriptor conversion and argument passing:

- `gfc_get_dataptr_offset` adjusts a descriptor data pointer to account for component, substring, inquiry, and scalar element subreferences after an array section.
- `get_array_charlen`, `transposed_dims`, `walk_coarray`, `get_coarray_as`, `is_explicit_coarray`, and the opening of `gfc_conv_expr_descriptor` prepare array expressions for passing as descriptors, pointer assignment, coarray handling, and temporary materialization.

## Control Flow

Descriptor operations are intentionally funneled through narrow helpers at the top of the file. Descriptor fields are addressed by fixed numeric positions guarded by `gcc_assert` checks against descriptor type shape. Later code rarely reaches directly into descriptor records; it calls these helpers to preserve descriptor layout abstraction.

Scalarization starts from an SS chain produced outside this chunk by walker routines that appear later in the file. `gfc_add_ss_to_loop` associates the chain with a `gfc_loopinfo`, recursively assigns loops for nested subscripts, and links nested loops into parent loop lists. `gfc_conv_ss_startstride` then determines loop rank from the first array-like SS, translates descriptors and section bounds, initializes constructor/function/intrinsic start/end/stride fields, and emits optional runtime bounds/extent checks. It recurses into nested loops.

`gfc_conv_loop_setup` is the main scalarizer preparation entry point. It calls `set_loop_bounds`, hoists scalar/subscript/vector/function/constructor setup code with `gfc_add_loop_ss_code`, performs `late_set_loop_bounds` for function result dimensions, materializes a temporary when dependency analysis requested one, and computes deltas through `gfc_set_delta` unless this loop is only computing an array parameter descriptor.

Loop body emission is split. `gfc_start_scalarized_body` declares loop variables and invokes `gfc_trans_preloop_setup` from outer to inner dimensions, calculating offset updates that are invariant inside each loop. `gfc_trans_scalarizing_loops` closes each dimension using `gfc_trans_scalarized_loop_end` and appends the nested `LOOP_EXPR`/`OMP_FOR` tree to `loop->pre`. `gfc_trans_scalarized_loop_boundary` is used for two-pass temporary assignments: it closes the loops that fill the temp, restores saved offsets, reopens inner loops with `Q` variables, and starts the copy-back body.

Array constructors use a separate but scalarizer-compatible pipeline. `trans_array_constructor` calculates character element length, determines rank/shape and whether dynamic realloc growth is required, fast-paths compile-time constant constructors through `trans_constant_array_constructor`, otherwise creates a temporary descriptor via `gfc_trans_create_temp_array`, then fills it with `gfc_trans_array_constructor_value`. Constructor values recurse into nested constructors, scalarize subarrays, generate implied-do `LOOP_EXPR`s, copy consecutive scalar constants with `memcpy`, and attach finalization when needed.

Indexing control flow bifurcates between scalarized section references and direct element references. Scalarized references call `conv_array_index_offset` for the current dimension, accumulating section/vector/element index logic, then `gfc_conv_scalarized_array_ref` adds stored offsets and builds a final array reference. Direct `AR_ELEMENT` references in `gfc_conv_array_ref` evaluate each subscript, optionally bounds-check lower and upper bounds, multiply by strides, add descriptor offset, then call `build_array_ref`.

Dependency resolution for assignments is handled before loop setup. `gfc_conv_resolve_dependencies` compares destination and RHS SS entries, checks explicit dependency markers, reallocatable LHS hazards, character substring overlap, scalar-reference temporaries, aliasing between different base symbols/components, equivalence, and frontend dependency resolver results. A detected dependency creates a `GFC_SS_TEMP` and adds it to the loop for two-pass scalarization.

The start of `gfc_conv_expr_descriptor` first walks the expression into SS form, peels non-copying transpose wrappers, decides whether a variable/function/constructor can be passed directly or must be copied to a temporary, handles direct-by-reference pointer assignment cases, initializes scalarizer loops, optionally materializes and fills a temporary, and then starts the descriptor-construction path for non-copying sections. The chunk ends while that section descriptor path is setting up coarray codimension assertions.

## State and Data Structures

- `gfc_ss_terminator` is a static sentinel used to terminate SS chains.
- `gfc_ss` nodes carry loop-local dimension mapping in `dim[]`, parent/nested SS links, `loop_chain` links, use flags, and ownership by `gfc_loopinfo`.
- `gfc_ss_info` is refcounted and stores the expression, SS type, string length, class container, scalar values, array descriptors, and subscript SS chains.
- `gfc_array_info` holds descriptor/data/offset state, saved offsets for second loops, shape, start/end/stride/delta arrays, vector/scalar subscript chains, and references to the frontend array ref.
- `gfc_loopinfo` holds scalarization dimension count, loop bounds, loop variables, loop order, reverse-loop decisions, pre/post blocks, nested/parent loop links, temporary SS, array-parameter mode, and temp-rank state.
- File-scope constructor bounds-check state uses `first_len`, `first_len_val`, and `typespec_chararray_ctor`; `trans_array_constructor` saves and restores these around nested constructor lowering.
- File-scope impure-function warning state uses `impure_name` while checking elemental index expressions for bounds-check side effects.

Descriptor state is repeatedly represented as GCC `tree` expressions rather than direct C++ objects. The key mutable descriptor fields in this chunk are data pointer, offset, dtype, span, stride, lower bound, upper bound, rank, version, elem_len, attribute, type, and CAF token.

## Dependencies

Internal GCC/Fortran dependencies visible in this chunk include:

- GCC tree construction and folding APIs: `fold_build*`, `build*`, `TREE_*`, `TYPE_*`, `DECL_*`, `COMPONENT_REF`, `ARRAY_REF`, `COND_EXPR`, `LOOP_EXPR`, `OMP_FOR`, constructors, labels, `walk_tree`, and builtins such as `BUILT_IN_MEMCPY` and `BUILT_IN_GOMP_ALLOC`.
- Fortran frontend type and descriptor helpers from included headers: `gfc_get_array_type_bounds`, `gfc_typenode_for_spec`, `gfc_get_nodesc_array_type`, `gfc_get_dtype`, `gfc_get_dtype_rank_type`, descriptor/class macros, `gfc_rank_cst`, and `gfc_array_index_type`.
- Expression lowering helpers: `gfc_conv_expr`, `gfc_conv_expr_lhs`, `gfc_conv_expr_val`, `gfc_conv_expr_type`, `gfc_conv_expr_descriptor`, `gfc_conv_intrinsic_function`, `gfc_conv_constant`, `gfc_conv_structure`, `gfc_trans_scalar_assign`, `gfc_conv_string_length`, and string copy/parameter helpers.
- Runtime/library allocation and packing hooks: `gfc_call_malloc`, `gfc_call_realloc`, `gfc_call_free`, `gfc_allocate_allocatable`, `gfc_allocate_using_caf_lib`, `gfc_allocate_using_malloc`, `gfor_fndecl_in_pack`, `gfor_fndecl_in_unpack`, and `gfor_fndecl_runtime_error`.
- Dependency and alias helpers: `gfc_check_dependency`, `gfc_dep_resolver`, `gfc_are_equivalenced_arrays`, `gfc_compare_types`, and frontend reference analysis helpers such as `gfc_ref_needs_temporary_p`.
- Class/polymorphic helpers: `gfc_class_vptr_get`, `gfc_class_data_get`, `gfc_class_len_get`, `gfc_class_vtab_size_get`, `gfc_resize_class_size_with_len`, `gfc_get_class_from_expr`, `gfc_get_class_from_gfc_expr`, and vtab lookup/building.
- Coarray/OpenMP state and helpers: `flag_coarray`, CAF token descriptors, `gfc_is_coarray`, OpenMP allocator attributes, and `ompws_flags`.

## Risks and Edge Cases

- Descriptor layout is position-sensitive. The field-index macros are guarded by asserts, but any mismatch with descriptor construction in `trans-types.cc` would break many helpers.
- The scalarizer relies on strict SS chain invariants. Several functions assert expected types/ranks and assume `gfc_walk_expr`/later walker functions have produced consistent `dim[]`, parent, and nested links.
- Bounds and stride expressions may have side effects. The chunk often uses `gfc_evaluate_now` to avoid duplicate evaluation, but several comments call out fragile cases, especially constructor and scalarizer ordering.
- Runtime bounds checking can introduce extra evaluations of impure elemental index functions; the code warns when this is detected.
- Dependency analysis is conservative and partly symbol/ref based. It explicitly notes TODOs for expression-based alias resolution and disabled loop shifting.
- Class/unlimited polymorphic arrays carry dynamic element sizes and class containers. Incorrect span/vptr/len propagation risks invalid element addressing or undersized temporaries.
- Character array constructors use global file-scope state for length checking. Nested constructors rely on save/restore discipline to avoid cross-contamination.
- `gfc_array_init_size` performs overflow tracking manually; zero-sized character elements and zero extents are special-cased to avoid division-by-zero and false overflow.
- Dummy-array repacking has multiple optional, partial, class-array, and no-repack paths. Incorrect packed/unpacked pointer comparisons could skip copy-back or free the wrong storage.
- `gfc_get_dataptr_offset` has a TODO for bounds checking of subreferenced element arrays.
- Several paths assume descriptor/data tree forms and use `gcc_unreachable` for unexpected tree/reference combinations, making frontend invariant violations likely to ICE.

## Unresolved Cross-Chunk References

- `gfc_conv_expr_descriptor` continues after line 8764. The remaining descriptor construction, pointer assignment handling, cleanup, and final return behavior must be read in the next chunk.
- SS walker definitions (`gfc_walk_expr`, `gfc_walk_array_ref`, `gfc_walk_subexpr`, elemental function walkers, etc.) are not in this chunk until after line 12906, outside the requested range, but this chunk depends heavily on their SS-chain invariants.
- Later allocation/component-copy APIs beginning after this chunk, such as allocatable duplication, allocatable component structure traversal, reallocation-on-assignment, and deferred/class array translation, are referenced or conceptually adjacent but not covered here.
- External helper implementations in `trans-expr.cc`, `trans-types.cc`, `dependency.cc`, runtime allocation/CAF code, and intrinsic lowering define many contracts used here but are not visible in this chunk.
- The chunk ends inside a coarray-specific branch in `gfc_conv_expr_descriptor`; the handling of `parm`, `parmtype`, `dtype`, `base`, `offset`, descriptor bounds/strides, `se->want_pointer`, `se->direct_byref`, and cleanup is unresolved here.


### chunk_b1262693d0c0_0002 lines 8765-13402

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

