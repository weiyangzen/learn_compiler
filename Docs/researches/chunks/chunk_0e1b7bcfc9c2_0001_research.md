# Chunk Research: chunk_0e1b7bcfc9c2_0001

Source: `sources/gcc/gcc/ada/gcc-interface/decl.cc`
Line range: 1-6972

## Scope

This chunk covers the opening declarations and the front half of GNAT's Ada-to-GCC declaration lowering implementation. The central API is `gnat_to_gnu_entity`, which maps Ada front-end `Entity_Id` values to GCC `tree` declarations or types, saves the GNAT-to-GNU association, and performs type/object/subprogram layout decisions. The chunk also includes public wrappers for type and field lookup, incomplete-type finalization, equivalent/cloned type resolution, array component type lowering, formal parameter lowering, subprogram profile construction, and small flag-setting helpers for array/storage/aliasing metadata.

## APIs And Entry Points

- `gnat_to_gnu_entity(Entity_Id gnat_entity, tree gnu_expr, bool definition)` is the main entry point. It accepts an Ada entity, optional initializer/renamed object expression, and a definition/reference mode, then returns a GCC declaration-like node or a saved expression for special cases.
- `gnat_to_gnu_field_decl(Entity_Id)` calls `gnat_to_gnu_entity` and unwraps `COMPONENT_REF` results to the referenced `FIELD_DECL`.
- `gnat_to_gnu_type(Entity_Id)`, `get_unpadded_type(Entity_Id)`, and `get_unpadded_extended_type(Entity_Id)` are type-oriented wrappers around entity translation.
- `finalize_from_limited_with()` drains the limited-with incomplete type list, updates pointer types, and refreshes subprogram profiles when dummy types appeared in profiles.
- `Gigi_Equivalent_Type(Entity_Id)` and `Gigi_Cloned_Subtype(Entity_Id)` normalize Ada entities to their backend representation or reuse another subtype's type identity/layout.
- `gnat_to_gnu_component_type(Entity_Id gnat_array, bool definition, bool debug_info_p)` builds the component type for array lowering, including component size clauses, padding, volatile/atomic component qualifications, and reverse storage order propagation.
- `gnat_to_gnu_param(...)` lowers one formal parameter to a `PARM_DECL` or, for shadow/out-only parameters, returns a type instead.
- `gnat_to_gnu_subprog_type(...)` constructs `FUNCTION_TYPE`/`METHOD_TYPE`, parameter declarations, copy-in/copy-out return records, builtin bindings, return-by-reference metadata, and profile update hooks for dummy incomplete types.
- `update_profiles_with(tree)` and its local helper `update_profile(Entity_Id)` rebuild subprogram trees whose profile depended on a dummy type.
- `gnu_ext_name_for_subprog`, `set_nonaliased_component_on_array_type`, `set_reverse_storage_order_on_array_type`, `set_typeless_storage_on_aggregate_type`, `set_universal_aliasing_on_type`, `same_discriminant_p`, and the first part of `array_type_has_nonaliased_component` are local utility helpers.

## Control Flow

`gnat_to_gnu_entity` starts by deriving common flags from the Ada entity: entity kind, type-ness, artificial/debug status, import/foreign convention state, equivalent type, cloned subtype, names, sizes, alignment, and direct Gigi representation attributes. It first handles special itype scoping, existing saved GNU trees, dummy full-view replacement, and assertions about required size/RM size and definition ordering.

The large `switch (kind)` handles:

- Components and discriminants by resolving corresponding/original components, triggering containing record elaboration when needed, or aborting on impossible out-of-context references.
- Named numbers, constants, variables, loop/out parameters, and exceptions by creating constants/variables, dealing with deferred constants, renamings, address clauses, volatile/export/import semantics, object size/alignment clauses, self-referential record sizes, allocated-by-reference objects, constrained-array-with-bounds templates, over-aligned stack objects, and debug materialization.
- Scalar and fixed-point types/subtypes by creating integer, boolean, enumeral, modular, fixed, or real GCC types; elaborating bounds with `elaborate_expression`; setting RM bounds/sizes; wrapping under-aligned or bit-packed array implementation types in records; and relating alias sets to parent/base types.
- Unconstrained and constrained arrays by building fat/thin/extended access support types, template records, index types, actual data arrays, object records, Fortran dimension ordering, packed-array implementation types, debug parallel types, bounds records, maximum-size annotations, alias set relationships, and non-aliased/reverse-storage/typeless-storage flags.
- String literal subtypes by deriving an array type from the base string type, including `1 .. 0` bounds for null strings.
- Record types and subtypes by constructing record/union nodes, parent fields for extensions, discriminant fields, component lists through `components_to_record`, copied/substituted layouts for constrained derived/subtype records, unchecked union handling, variant/rep annotation through `annotate_rep`, and debug subtype marker records.
- Access types by selecting direct designated, full-view, or dummy designated types; handling limited-with and completed Taft Amendment types; building normal pointers, fat pointers, extended access pointers, self-referential pointers, void pointers in annotation/LTO fallbacks; and deferring dummy completion when needed.
- Access-to-protected-subprogram, access subtypes, class-wide, private/incomplete, concurrent, label, block/loop, and abstract-state entities through representation redirection, dummy creation, minimal annotation-only records, or error marker placeholders.
- Subprogram types/functions/procedures by alias forwarding, profile construction, calling-convention attributes, address clauses represented as by-reference variables, type declarations for subprogram types, function declarations for callable entities, canonical allocation routine reuse, intrinsic always-inline extern handling, and debug imported declarations for renamings.

After the switch, common type finalization processes attributes, validates size/alignment, applies padding, annotates RM size/alignment/Esize back to the front end, elaborates variable-size global type sizes and field offsets into variables, checks atomic accessibility, sets by-reference/user-alignment/universal-aliasing/mode flags, relates derived alias sets, applies volatile/atomic type qualifiers, creates or updates the `TYPE_DECL`, saves the association, processes deferred declaration contexts, fills delayed enumeration/floating bounds, drains deferred incomplete lists, fixes limited-with references, restores `force_global`, and forces original itype processing for packed array implementation types.

## State And Data

- `defer_incomplete_level` and `defer_incomplete_list` form a nesting-aware queue of dummy incomplete types that should be completed after recursive record/array/subprogram processing unwinds.
- `defer_limited_with_list` holds incomplete types from limited-with clauses and completed Taft Amendment cases that must be delayed until a safer unit boundary or `finalize_from_limited_with`.
- `annotate_value_cache` is declared here for later size/value back-annotation helpers outside this chunk.
- `dummy_to_subprog_map` maps dummy GCC types to Ada subprogram entities whose profiles mention them; `TYPE_DUMMY_IN_PROFILE_P` marks the dummy until `update_profiles_with` rebuilds affected profiles.
- Type and decl state is stored heavily in GCC tree flags and fields: `TYPE_SIZE`, `TYPE_ADA_SIZE`, `TYPE_RM_SIZE`, `TYPE_ALIGN`, `TYPE_CANONICAL`, `TYPE_POINTER_TO`, `TYPE_REFERENCE_TO`, `TYPE_OBJECT_RECORD_TYPE`, `TYPE_CI_CO_LIST`, `DECL_BY_REF_P`, `DECL_POINTS_TO_READONLY_P`, `DECL_CAN_NEVER_BE_NULL_P`, and GNAT/GCC association tables via `save_gnu_tree`.
- Front-end state is also back-annotated with `Set_Alignment`, `Set_Esize`, `Set_RM_Size`, `Set_Component_Size`, and `Set_Mechanism`.

## Dependencies

This chunk depends on GCC middle-end tree APIs and Ada front-end accessors included at the top: `tree`, layout, folding, stor-layout, aliasing, diagnostics, demangling, GNAT `sinfo/einfo/atree` entity/node accessors, and Ada-specific helpers from `ada-tree.h` and `gigi.h`.

Important helper calls whose implementations are outside this chunk include `create_var_decl`, `create_type_decl`, `create_subprog_decl`, `finish_subprog_decl`, `create_field_decl`, `finish_record_type`, `process_attributes`, `maybe_pad_type`, `make_type_from_size`, `make_dummy_type`, `update_pointer_to`, `build_dummy_unc_pointer_types`, `build_template_type`, `build_unc_object_type`, `components_to_record`, `build_subst_list`, `copy_and_substitute_in_layout`, `annotate_rep`, `validate_size`, `validate_alignment`, `check_ok_for_atomic_type`, `type_for_atomic_builtin_p`, `resolve_atomic_builtin`, and `intrin_profiles_compatible_p`.

Platform and configuration dependencies include `TARGET_DLLIMPORT_DECL_ATTRIBUTES`, `TARGET_64BIT`, `MAIN_STACK_BOUNDARY`, `PREFERRED_STACK_BOUNDARY`, `TARGET_VTABLE_USES_DESCRIPTORS`, `MINIMUM_ATOMIC_ALIGNMENT`, `STRICT_ALIGNMENT`, pointer mode validation, return-in-memory target hooks, and C++ ABI demangling.

## Risks And Edge Cases

- `gnat_to_gnu_entity` is re-entrant: translating one type can complete or save another. The `maybe_present`, `saved`, `this_deferred`, and temporary save/clear/restore patterns are essential. A missed association update can create duplicate types, stale dummy types, or broken alias sets.
- Incomplete, private, limited-with, Taft Amendment, and dummy types are high risk. Completion may be immediate, deferred by recursion level, deferred to unit finalization, or tied to subprogram profile rebuilding.
- Object lowering mixes representation clauses, address clauses, imported/exported volatility, renamings, debug materialization, and dynamic allocation. Small changes can affect ABI, elaboration side effects, or whether an object is a real decl versus a saved expression.
- Array lowering has several ABI/debug representations: unconstrained fat pointer, extended access pointer, thin object record, packed implementation type, Fortran ordering, bit-packed justified modular records, and debug parallel bound records. Alias and field reuse for dummy fat pointers is intentionally preserving FIELD_DECL identity.
- Record extension and discriminant handling uses placeholder expressions and temporary dummy parent references that are later patched. The ordering is fragile because parent subtype constraints can refer back to fields being created.
- Subprogram profile construction encodes Ada parameter mechanisms, CICO return records, pure/noreturn qualifiers, C++ method detection, variadic truncation, builtin resolution, return-by-reference variants, and profile updates for incomplete types. This directly affects call ABI.
- Back-annotation can saturate or approximate sizes for self-referential or overflowing types. These values are used later for representation validation and debug info, so over-eager simplification is risky.
- The chunk ends mid-function at `array_type_has_nonaliased_component`; the final decision for non-derived, non-pointer element arrays is outside this requested range.

## Unresolved Cross-Chunk References

- `array_type_has_nonaliased_component` continues after line 6972 and its final element-type predicate is not visible in this chunk.
- The many declared helpers at lines 190-250 are largely implemented after this chunk, including expression/reference elaboration, field/component record construction, representation annotation, size/alignment validation, substitution/layout copying, atomic builtin checks, and name construction.
- `annotate_value_cache` is declared here but used by `annotate_value` outside this range.
- `intrin_profiles_compatible_p` and related intrinsic compatibility helpers are only declared/used in this chunk; their detailed checks are later in the file.
- `simple_constant_p`, `annotate_object`, `get_variant_part`, `substitute_in_type`, `rm_size`, and name helper implementations are referenced before their definitions in later chunks.
