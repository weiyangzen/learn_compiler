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
