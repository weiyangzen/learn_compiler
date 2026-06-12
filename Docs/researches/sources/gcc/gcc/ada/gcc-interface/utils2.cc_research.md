# Research: sources/gcc/gcc/ada/gcc-interface/utils2.cc

## Purpose

`utils2.cc` is a GNAT-to-GCC bridge utility layer for constructing and normalizing GCC `tree` IR nodes that implement Ada semantics. It centralizes expression building for arithmetic, comparisons, references, atomic accesses, allocators, exception-raising calls, constructors, and storage-model rewrites. In practice, this file is one of the main semantic adaptation layers between the Ada front end (`atree`, `einfo`, `sinfo`, `gigi`) and the GCC middle end (`tree`, folders, builtins, modes, aliasing, layout).

## Important APIs/data structures

- Core tree helpers:
  - `get_base_type`, `known_alignment`, `find_common_type`
  - `build_binary_op`, `build_unary_op`, `build_cond_expr`, `build_compound_expr`
  - `build_component_ref`, `gnat_build_constructor`
- Atomic helpers:
  - `resolve_atomic_size`
  - `build_atomic_load`, `build_atomic_store`
  - `build_load_modify_store`
- Allocation/deallocation helpers:
  - `build_call_alloc_dealloc`
  - `build_allocator`
  - internal `maybe_wrap_malloc` / `maybe_wrap_free`
- Exception helpers:
  - `build_call_raise`, `build_call_raise_column`, `build_call_raise_range`
  - internal `expand_sloc`, `build_goto_raise`
- Storage-model helpers:
  - `build_storage_model_copy`, `build_storage_model_load`, `build_storage_model_store`
  - `instantiate_load_in_expr`, `instantiate_load_in_array_ref`
- Expression stabilization/rewrite helpers:
  - `gnat_mark_addressable`, `gnat_save_expr`, `gnat_protect_expr`
  - `gnat_stabilize_reference`, `gnat_rewrite_reference`
  - `gnat_invariant_expr`
- GCC/GNAT data structures used pervasively:
  - GCC `tree`, `machine_mode`, `constructor_elt`, built-in function IDs, `location_t`
  - GNAT `Node_Id`, `Entity_Id`
  - GNAT type predicates/macros such as `TYPE_IS_FAT_POINTER_P`, `TYPE_MODULAR_P`, `TYPE_HAS_ACTUAL_BOUNDS_P`, `TYPE_IS_PADDING_P`

## Control flow

- Type normalization is the first recurring phase. Many entry points strip padding, justified modular wrappers, extra subtypes, view conversions, or placeholder-sensitive wrappers before building IR.
- `build_binary_op` is the dominant dispatcher. It branches by `tree_code` and special-cases:
  - assignment/init into aggregates and padded objects
  - array indexing and slicing
  - boolean short-circuiting
  - array equality/ordering via `compare_arrays_for_equality` and `compare_arrays_for_ordering`
  - fat/extended pointer equality
  - modular arithmetic, including non-power-of-two moduli via `nonbinary_modular_operation`
  - pointer arithmetic and shifts
- `build_unary_op` similarly dispatches on address-taking, indirect references, modular negate/not, truth negation, and conversions. It contains several important address-folding fast paths, especially around `ADDR_EXPR`, `INDIRECT_REF`, `CONSTRUCTOR`, and padded records.
- Atomic handling is intentionally strict:
  - `resolve_atomic_size` validates the object size against supported builtins.
  - `build_atomic_load` / `build_atomic_store` map Ada atomic accesses to GCC atomic builtins with relaxed or sequentially consistent memory models.
  - `build_load_modify_store` reconstructs the underlying object from a previously built atomic load, performs the local modification on a saved temporary, then emits a store back.
- Allocation flow:
  - `build_allocator` determines whether the result is a plain pointer, fat pointer, thin pointer, or extended pointer.
  - It computes the storage size, calls `build_call_alloc_dealloc`, then emits initialization either as a normal assignment or via storage-model hooks.
  - For over-aligned objects, `maybe_wrap_malloc` allocates a wrapper object, stores the original allocator result immediately before the aligned payload, and returns the aligned field address; `maybe_wrap_free` reverses that scheme.
- Reference-stabilization helpers recursively rewrite reference trees so side effects happen once and placeholder-sensitive references remain valid through lowering.

## Dependencies

- GCC middle-end headers and services:
  - `tree.h`, `fold-const.h`, `builtins.h`, `expmed.h`, `stor-layout.h`, `varasm.h`, `optabs-query.h`, `alias.h`, `tree-inline.h`
- GNAT front-end headers:
  - `ada.h`, `types.h`, `atree.h`, `sinfo.h`, `einfo.h`, `fe.h`, `ada-tree.h`, `gigi.h`
- Runtime/exception linkage:
  - `gnat_raise_decls`, `gnat_raise_decls_ext`, `malloc_decl`, `free_decl`
- Layout/alignment hooks:
  - target allocator alignment query
  - type/mode construction helpers such as `gnat_type_for_mode`, `gnat_type_for_size`

## Integration points

- Called by GNAT front-end lowering when Ada source constructs must become GCC `tree` IR with Ada-correct semantics.
- Couples semantic information from GNAT AST/entity tables (`Node_Id`, `Entity_Id`) to GCC nodes, especially for exception locations, storage pools, and storage models.
- Emits GCC builtins directly for `memcmp`, atomic load/store builtins, and low-level allocator/free calls.
- Coordinates with runtime exception machinery by building calls or gotos to raise routines and local-raise labels.
- Assumes compatibility with GCC gimplification and folding rules; several comments explicitly defend shapes that are chosen to survive later middle-end passes.

## Risks

- This file encodes many Ada-specific invariants in ad hoc tree-shape logic. Incorrect assumptions about conversions, padding, placeholder expressions, or aliasing can silently miscompile rather than fail early.
- Array and fat-pointer comparisons depend on detailed representation knowledge, including null/superflat handling and bounds placement.
- Atomic load/modify/store is only partially atomic by design: the load and store are atomic individually, but the sequence is not. Callers must not mistake it for a read-modify-write primitive.
- Alignment-sensitive allocator wrapping is easy to break if pointer size, target allocator guarantees, or wrapper layout assumptions change.
- Storage-model rewriting traverses arbitrary expression trees; unsupported node shapes or missed propagation of `TREE_READONLY`, `TREE_THIS_VOLATILE`, or `TREE_THIS_NOTRAP` can create backend-visible inconsistencies.
- The file is large and highly coupled. Small edits in generic helpers like `build_binary_op` or `build_unary_op` can regress unrelated lowering paths.

## Test/build signals

- Build signals:
  - depends on full GCC front-end/middle-end headers and GNAT front-end headers
  - contains many `gcc_assert`, `gcc_unreachable`, and `gigi_checking_assert` checks that act as debug-build invariants
  - uses target-dependent mode/alignment helpers, so portability issues often surface during bootstrap on unusual architectures
- Behavioral signals:
  - array comparison lowering reaches `memcmp` or synthesized per-dimension logic
  - atomic accesses lower to `BUILT_IN_ATOMIC_LOAD_N` / `BUILT_IN_ATOMIC_STORE_N`
  - allocator lowering may inject wrapper logic for over-aligned types
  - exception-check lowering should embed source filename/line/column data through `expand_sloc`
- There are no local unit tests in the file; confidence relies on GCC/GNAT bootstrap, Ada ACATS-style coverage, and target-specific runtime/compiler regression suites that exercise aggregates, modular arithmetic, atomics, allocators, and exception checks.
