# Research: sources/gcc/gcc/fortran/class.cc

## Purpose
`class.cc` implements the Fortran front end support for Fortran 2003 polymorphism and object-oriented features. It defines how CLASS entities are represented as synthetic derived-type containers with `_data`, `_vptr`, and, for unlimited polymorphic values, `_len`; how vtables and vtypes are generated; how finalization wrappers are synthesized; and how type-bound procedures are looked up through inheritance.

## Important APIs and Data Structures
- `gfc_fix_class_refs`, `gfc_add_component_ref`, `gfc_add_class_array_ref`, `gfc_is_class_array_ref`, `gfc_is_class_scalar_expr`, and `gfc_is_class_container_ref` normalize and classify references to CLASS containers and their `_data` members.
- `gfc_class_initializer` builds a structure constructor for CLASS pointer initialization, setting `_vptr` from the dynamic or declared type and `_data` from the initializer or `NULL`.
- `gfc_hash_value` and `gfc_intrinsic_hash_value` compute SDBM-style reduced hashes used as type identifiers in vtables.
- `gfc_build_class_symbol` creates the synthetic `__class_*` derived type with `_data`, `_vptr`, and optional `_len` components, then rewrites the original typespec to point at that class container.
- `gfc_change_class` rebuilds CLASS metadata for associate names or rank-changing resolution cases.
- `gfc_find_derived_vtab`, `gfc_find_vtab`, and the internal `find_intrinsic_vtab` create or find `__vtab_*` variables and `__vtype_*` derived types with `_hash`, `_size`, `_extends`, `_def_init`, `_copy`, `_final`, `_deallocate`, plus type-bound procedure pointer components.
- `gfc_is_finalizable` and `gfc_may_be_finalized` determine whether finalization is required and expose the final wrapper expression.
- `gfc_find_typebound_proc`, `gfc_find_typebound_user_op`, `gfc_find_typebound_intrinsic_op`, and `gfc_get_tbp_symtree` search or create type-bound procedure metadata.
- Major synthetic structures are ordinary `gfc_symbol`, `gfc_component`, `gfc_expr`, `gfc_code`, `gfc_namespace`, `gfc_typebound_proc`, and `gfc_finalizer` nodes.

## Control Flow
Reference normalization starts with a CLASS expression, tracks the current `gfc_typespec` through its `gfc_ref` chain, and inserts `_data` references when subobject access would otherwise address the container itself. Array/scalar detection helpers handle both explicit `_data` and omitted `_data` forms.

Class symbol construction first decides whether the container can be built now, derives a stable name from the declared type and array/pointer/allocatable shape, finds or creates the class derived type in the right namespace, appends synthetic components, then rewrites the original typespec and clears consumed symbol attributes.

Vtab creation is lazy. `gfc_find_derived_vtab` chooses a top-level or module namespace, derives `__vtab_*` and `__vtype_*` names, creates the vtype components, synthesizes default initializer/copy/deallocation/finalization procedures as contained namespaces, populates type-bound procedure components, initializes the vtab variable, then commits or rolls back symbols. `gfc_find_vtab` routes derived and class types to this path and intrinsic types to `find_intrinsic_vtab`.

Finalization wrapper generation is the largest local flow. It determines whether an ancestor wrapper, local finalizers, allocatable components, or nested finalizable components require work. When needed, it creates a wrapper procedure with assumed-rank array, byte stride, and coarray-finalization flag arguments. It emits front-end `gfc_code` for rank/size/stride bookkeeping, SELECT CASE dispatch to rank-specific or elemental finalizers, scalarized pointer access through `C_LOC`, `TRANSFER`, and `C_F_POINTER`, cleanup of allocatable/finalizable components, and final ancestor-wrapper calls.

## Dependencies
The file includes `gfortran.h`, `constructor.h`, and `target-memory.h`. It relies heavily on symbol-table helpers, type/component lookup, namespace creation, expression/code constructors, intrinsic-call builders, array specs, finalizer lists, and the constructor API. It also uses `gfc_element_size` for intrinsic vtab `_size` initialization and `gfc_default_initializer` for default vtab values.

## Integration Points
This file is central to semantic resolution and lowering preparation for polymorphic Fortran. Other front-end stages consume the generated class containers, vtab variables, vtype components, copy/final/deallocate procedure pointers, and normalized `_data` references. The finalizer wrapper code it synthesizes is later resolved and translated like normal front-end code. Type-bound procedure lookup supports calls, operators, inheritance, access checks, and vtab procedure-pointer layout.

## Risks
- Synthetic symbol naming must remain unique yet stable across modules, contained namespaces, class ranks, coranks, and long type names; hash fallback raises collision sensitivity.
- Reference rewriting is fragile because missing or extra `_data` references change backend type interpretation.
- Vtab layout is positional in places, especially `_final` lookup in `gfc_is_finalizable`; adding or reordering components can break assumptions.
- Finalization wrapper generation manually constructs complex trees; incorrect rank, stride, `INTENT`, pointer, coarray, or assumed-rank handling can cause invalid code or missed finalization.
- Symbol commit/undo paths are important because this file creates symbols during resolution/code generation, where unexpected rollback state can corrupt later processing.

## Test and Build Signals
Relevant signals are successful compilation of CLASS, SELECT TYPE, inheritance, type-bound procedure, unlimited polymorphic, finalization, allocatable component, recursive type, and polymorphic array tests. Internal build signals include no `gcc_assert` failures while constructing `_data`/`_vptr` refs, vtab/vtype components, finalizer wrapper code, and type-bound lookup. Diagnostics around maximum extension level, private type-bound procedures, and missing/error derived components are explicit behavior to cover.
