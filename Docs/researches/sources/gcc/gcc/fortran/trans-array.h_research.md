# Research: sources/gcc/gcc/fortran/trans-array.h

## Purpose
`trans-array.h` is the public declaration surface for GCC Fortran's array translation layer. It exposes the routines that lower Fortran array semantics into GCC `tree` IR: descriptor creation and mutation, array allocation and deallocation helpers, scalarization support, array-expression walkers, temporary-array construction, parameter passing, allocatable component management, and constant array constructor helpers. The header itself does not implement behavior; its role is to define the cross-module contract used by the rest of the Fortran frontend.

## Important APIs/data structures
- `gfc_array_allocate`, `gfc_trans_create_temp_array`, `gfc_trans_auto_array_allocation`, `gfc_trans_deferred_array`, and `gfc_trans_static_array_pointer` form the allocation/lifetime API for runtime and compiler-generated arrays.
- `gfc_walk_expr`, `gfc_walk_subexpr`, `gfc_walk_array_ref`, `gfc_walk_elemental_function_args`, `gfc_walk_intrinsic_function`, and the `gfc_ss` / `gfc_ss_info` family define the scalarization and array-expression traversal contract.
- `gfc_init_loopinfo`, `gfc_start_scalarized_body`, `gfc_trans_scalarizing_loops`, `gfc_trans_scalarized_loop_boundary`, `gfc_conv_loop_setup`, `gfc_set_delta`, and `gfc_conv_resolve_dependencies` expose loop construction around scalarized array evaluation through `gfc_loopinfo`.
- Descriptor accessors and mutators such as `gfc_conv_descriptor_data_get`, `gfc_conv_descriptor_rank`, `gfc_conv_descriptor_stride_get`, `gfc_conv_descriptor_lbound_set`, and `gfc_get_descriptor_offsets_for_info` abstract the layout of Fortran array descriptors.
- Array bound/size helpers like `gfc_tree_array_size`, `gfc_full_array_size`, `gfc_get_array_span`, `gfc_conv_array_extent_dim`, `gfc_conv_descriptor_size`, and `gfc_conv_descriptor_cosize` provide size and extent computations used across lowering.
- Allocatable-component helpers such as `gfc_duplicate_allocatable`, `gfc_copy_alloc_comp`, `gfc_nullify_alloc_comp`, `gfc_deallocate_alloc_comp`, `gfc_allocate_pdt_comp`, and CAF-aware variants expose deep-copy/finalization logic for derived types and coarrays.
- `gfc_conv_array_parameter` and `gfc_conv_expr_descriptor` are key bridges from expressions into call arguments and descriptor-valued temporaries.
- `gfc_constant_array_constructor_p` and `gfc_build_constant_array_constructor` provide constant-foldable array construction hooks used by the implementation in `trans-array.cc`.

## Control flow
This header encodes control flow indirectly by grouping the stages of array lowering. Frontend code typically walks an expression into an `ss` chain, initializes `gfc_loopinfo`, computes loop bounds and deltas, emits scalarizing loops, and uses descriptor helpers to materialize data/shape metadata. Allocation-oriented code takes a separate path through `gfc_array_allocate` or temporary-array builders, then uses descriptor setters to publish the resulting storage. Call lowering routes through `gfc_conv_array_parameter`, which may reuse descriptor and bound helpers. Because this is a declaration file, sequencing is defined by callers and by `trans-array.cc` implementations rather than inside the header.

## Dependencies
- GCC middle-end IR types are visible through pervasive use of `tree`, `const_tree`, `stmtblock_t`, and `record`-like descriptor access.
- Fortran frontend structures such as `gfc_expr`, `gfc_symbol`, `gfc_se`, `gfc_ss`, `gfc_loopinfo`, `gfc_interface_mapping`, `gfc_array_spec`, `gfc_actual_arglist`, and `gfc_wrapped_block` are fundamental to nearly every declaration.
- OpenMP and coarray lowering appear directly in signatures via `gfc_omp_namelist` and CAF-specific helpers such as `gfc_caf_is_dealloc_only` and `gfc_reassign_alloc_comp_caf`.
- Constant construction APIs in `trans-const.h` are a natural dependency partner even though this header only declares the array side; the implementation file includes both.

## Integration points
- Included by many frontend translation units, including `trans-array.cc`, `trans-expr.cc`, `trans-intrinsic.cc`, `trans-io.cc`, `trans-openmp.cc`, `trans-stmt.cc`, `trans-types.cc`, `trans.cc`, and `trans-decl.cc`, so its signatures are effectively a shared ABI inside the frontend.
- `trans-stmt.cc` uses `gfc_array_allocate` for `ALLOCATE` lowering, while expression and intrinsic lowering use walkers, scalarization helpers, and constant-array builders.
- Descriptor getters/setters integrate with runtime descriptor layout expectations and with other translator modules that need rank, bounds, span, or token fields without duplicating layout knowledge.
- The presence of both CAF-aware and non-CAF allocatable helpers shows that this header is also an integration seam between generic lowering and parallel/coarray-specific code paths.

## Risks
- The header is broad and tightly coupled: a signature change can break many translator units at once, especially around descriptor APIs and scalarization state types.
- Many functions encode descriptor layout assumptions behind opaque helpers; mismatches between declarations and implementation would produce subtle IR bugs rather than immediate compile errors.
- Allocation and deep-copy helpers carry semantics for finalization, polymorphism, PDTs, and coarrays; misuse by callers can create leaks, double finalization, or descriptor corruption.
- Optional/defaulted parameters in C++ declarations, such as some allocatable-component helpers and `gfc_walk_array_ref`, increase the chance of behavior drift if call sites rely on implicit defaults without noticing interface changes.

## Test/build signals
- The header is part of the Fortran frontend build graph and is referenced by `config-lang.in` indirectly through translation units that include it, so syntax or type errors surface during GCC frontend compilation.
- ChangeLog entries in 2023-2025 reference repeated updates to `gfc_array_allocate`, descriptor helpers, and parameter conversion, which signals this API evolves with new lowering requirements and deserves regression coverage when touched.
- Functional signals for this interface come from Fortran frontend tests exercising array allocation, descriptor passing, scalarized array expressions, OpenMP/coarray interactions, allocatable derived-type components, and constant array constructors.
