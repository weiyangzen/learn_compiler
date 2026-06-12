# Research: sources/gcc/gcc/ada/gcc-interface/decl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0e1b7bcfc9c2_0001: lines 1-6972
- chunk_e9144190568d_0002: lines 6973-11348

## Synthesized Findings

### chunk_0e1b7bcfc9c2_0001 lines 1-6972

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


### chunk_e9144190568d_0002 lines 6973-11348

# Chunk Research: chunk_e9144190568d_0002

Source path: `sources/gcc/gcc/ada/gcc-interface/decl.cc`  
Line range: 6973-11348

## Scope And Role

This chunk covers the late helper layer of the Ada GCC interface declaration translator. It starts at the final return of `array_type_has_nonaliased_component` from the previous chunk, then defines helpers for compile-time address detection, array bound/template construction, pragma attribute collection, expression elaboration, record component layout, representation annotation, discriminant substitution, constrained record layout copying, packed-array debug associations, type substitution, RM size calculation, entity naming, and module init/destroy.

The code is not a standalone subsystem: most entry points here are called from earlier `gnat_to_gnu_entity` record/type/object translation logic and from other files in `gcc-interface`. This chunk owns many of the low-level routines that turn GNAT representation semantics into GCC `tree` layout, debug, and annotation data.

## APIs And Visible Entry Points

Externally visible functions in this chunk:

- `elaborate_entity(Entity_Id)`: elaborates bounds or discriminant constraints that must be evaluated at an entity definition point.
- `build_template_type(Entity_Id, tree, tree, tree *, tree &, bool)`: builds or reuses array template record fields for unconstrained/fat-pointer array bounds and optionally emits index types and maximum element counts.
- `annotate_object(Entity_Id, tree, tree, bool)`: back-annotates GNAT object size/alignment from GCC layout.
- `get_variant_part(tree)`: returns the internal qualified-union field that represents a record variant part.
- `substitute_in_type(tree, tree, tree)`: copies a GCC type while replacing placeholder references to a field with another placeholder-bearing expression.
- `rm_size(tree)`: returns Ada RM size, distinct from padded GCC `TYPE_SIZE` where needed.
- `get_entity_name(Entity_Id)`, `create_concat_name(Entity_Id, const char *)`, and `concat_name(tree, const char *)`: produce encoded/internal GCC identifiers.
- `init_gnat_decl()` and `destroy_gnat_decl()`: create and clear per-module hash tables, including `annotate_value_cache` and `dummy_to_subprog_map`.

Major static helpers include:

- Bound and size predicates: `compile_time_known_address_p`, `flb_cannot_be_superflat`, `range_cannot_be_superflat`, `constructor_address_p`, `allocatable_size_p`, `initial_value_needs_conversion`, `update_n_elem`, `maybe_saturate_size`, `validate_size`, `set_rm_size`, `validate_alignment`, and `promote_object_alignment`.
- Elaboration helpers: `elaborate_expression`, `elaborate_expression_1`, `elaborate_expression_2`, `elaborate_reference`, and `elaborate_reference_1`.
- Attribute helpers: `prepend_one_attribute`, `prepend_one_attribute_pragma`, and `prepend_attributes`.
- Record layout helpers: `adjust_packed`, `gnat_to_gnu_field`, `components_need_strict_alignment`, `field_is_artificial`, `field_has_self_size`, `field_has_variable_size`, `compare_field_bitpos`, `reverse_sort_field_list`, `gnu_field_to_gnat`, `warn_on_field_placement`, `warn_on_list_placement`, and `components_to_record`.
- Annotation and substitution helpers: `annotate_value`, `purpose_member_field`, `annotate_rep`, `build_position_list`, `build_subst_list`, `build_variant_list`, `create_field_decl_from`, `create_rep_part`, `get_rep_part`, `create_variant_part_from`, `copy_and_substitute_in_size`, `is_stored_discriminant`, and `copy_and_substitute_in_layout`.
- Atomic and intrinsic helpers: `simple_constant_p`, `check_ok_for_atomic_type`, `type_for_atomic_builtin_p`, `resolve_atomic_builtin`, `intrin_arglists_compatible_p`, `intrin_return_compatible_p`, and `intrin_profiles_compatible_p`.
- Packed array debug helper: `associate_original_type_to_packed_array`.

The file ends by including generated GC metadata through `#include "gt-ada-decl.h"`.

## Control Flow

The early helpers are mostly predicate and conversion utilities. `compile_time_known_address_p` unwraps constants and `System'To_Address` conversions before checking static value status. `flb_cannot_be_superflat` and `range_cannot_be_superflat` reason about whether array bounds can become superflat by reducing GNAT bounds to signed size trees and comparing `HB >= LB - 1`. `update_n_elem` combines array dimension sizes and returns `NULL_TREE` on constant overflow.

`build_template_type` iterates over array dimensions, reversing traversal for Fortran convention. For each index it creates or reuses low/high-bound fields in a template record, builds self-referential component references from the template expression, computes a size-index high bound that handles possible superflat ranges, and optionally updates maximum array size. At the end it finalizes the template record when fields were newly created.

Expression elaboration flows through `elaborate_expression` into `elaborate_expression_1`. It skips already-saved trees, static side-effect-free expressions, and discriminants when no value is required. The core helper decides whether to introduce a variable or `SAVE_EXPR` based on constness, read-only backing variables, global context, loop bounds, optimization level, and debug-info needs. `elaborate_reference` rewrites renamed-object references via `gnat_rewrite_reference`, elaborating subexpressions and preserving special handling for fat pointer components and constant pointer displacements.

Record construction is centered on `gnat_to_gnu_field` and `components_to_record`. `gnat_to_gnu_field` translates one GNAT component into a GCC `FIELD_DECL`, applying representation clauses, packing, size validation, strict-alignment rules, reverse storage order handling, volatile/aliased flags, atomic/full-access checks, and special discriminant metadata. `components_to_record` walks a component list, creates fields in Ada-specific ordering, recursively builds variant records and qualified unions, extracts representation-clause fields into REP parts, optionally reorders problematic fields, warns about questionable layout, appends variant parts, and finally calls `finish_record_type`.

Representation annotation flows from GCC layout back into GNAT metadata. `build_position_list` flattens field positions, including internal REP and variant fields unless told not to flatten variants. `annotate_rep` uses that list to set `Component_Bit_Offset`, `Esize`, normalized positions, and inherited extension component data. `annotate_value` converts GCC size/position expressions into GNAT representation-info nodes, caching expression/decl mappings and supporting constants, discriminant references, variables, arithmetic, boolean, comparison, and limited call inlining.

Constrained record layout copying uses `build_subst_list` to map discriminant fields to elaborated constraint expressions, then `build_variant_list` to decide which variants remain reachable after substitution. `copy_and_substitute_in_layout` builds a new record layout from an old one by copying fields, substituting discriminant-dependent sizes/positions, flattening statically selected variants, rebuilding qualified unions for remaining variants, and finalizing the new type. `create_field_decl_from`, `create_variant_part_from`, and `copy_and_substitute_in_size` perform the lower-level tree copying.

The final utility section handles RM size retrieval, Ada/GCC naming, and lifecycle setup/teardown for module-level caches.

## State And Data

Important mutable or persistent state visible in this chunk:

- `annotate_value_cache` is populated by `annotate_value` and initialized/destroyed by `init_gnat_decl`/`destroy_gnat_decl`.
- `dummy_to_subprog_map` is also initialized/destroyed here, although its use is outside this chunk.
- `annotate_value` has a static `var_count` used to number dynamic representation-info values.
- GNAT nodes are mutated through setters such as `Set_Esize`, `Set_Alignment`, `Set_Component_Bit_Offset`, `Set_Normalized_Position`, `Set_Normalized_First_Bit`, and `Set_Present_Expr`.
- GCC tree nodes are mutated extensively: `TYPE_FIELDS`, `TYPE_SIZE`, `TYPE_SIZE_UNIT`, `TYPE_ADA_SIZE`, `TYPE_ALIGN`, `TYPE_NAME`, `TYPE_PACKED`, `TYPE_REVERSE_STORAGE_ORDER`, `DECL_CHAIN`, `DECL_CONTEXT`, `DECL_SIZE`, `DECL_FIELD_OFFSET`, `DECL_FIELD_BIT_OFFSET`, `DECL_QUALIFIER`, discriminant metadata, volatile flags, and internal/artificial markers.
- `save_gnu_tree` and `present_gnu_tree` cache GNAT-to-GCC associations for expressions, fields, and types.

The `vinfo_t` struct stores temporary variant construction data: variant record type, variant field name, qualifier expression, representation-clause status, and packedness.

## Dependencies

This chunk depends heavily on GNAT frontend APIs and predicates: `Ekind`, `Etype`, `Scope`, `Underlying_Type`, `First_Entity`, `First_Non_Pragma`, `Variant_Part`, `Component_Items`, `Component_Clause`, `Discriminant_Constraint`, `Stored_Constraint`, `First_Stored_Discriminant`, `Original_Record_Component`, `Corresponding_Record_Component`, representation pragmas, convention/alignment/packing flags, and many `Set_*` annotation routines.

It also depends on GCC middle-end tree infrastructure: `tree`, `TREE_CODE`, `TYPE_*`, `DECL_*`, `build*`, `size_binop`, `convert`, `fold_convert`, `layout_decl`, `finish_record_type`, `create_field_decl`, `create_var_decl`, `create_type_decl`, `build_position_list`, vector containers, GGC hash tables, builtins, machine modes, and alias-set helpers.

Several helpers called here are defined outside this chunk or earlier in the file, including `gnat_to_gnu`, `gnat_to_gnu_type`, `gnat_to_gnu_entity`, `gnat_to_gnu_field_decl`, `maybe_pad_type`, `make_packable_type`, `make_type_from_size`, `validate_alignment`, `check_ok_for_atomic_type`, `type_for_nonaliased_component_p`, `return_type_with_variable_size_p`, `type_is_padding_self_referential`, `TYPE_CONTAINS_TEMPLATE_P`, `TYPE_IS_FAT_POINTER_P`, `TYPE_IS_PADDING_P`, `TYPE_JUSTIFIED_MODULAR_P`, `SUBSTITUTE_IN_EXPR`, `CONTAINS_PLACEHOLDER_P`, and reporting helpers such as `post_error_ne_tree`.

Target and configuration dependencies include `BITS_PER_UNIT`, `BITS_PER_WORD`, `BIGGEST_ALIGNMENT`, `MAX_FIXED_MODE_SIZE`, `MINIMUM_ATOMIC_ALIGNMENT` when defined, `ptr_mode`, `double_float_alignment`, `double_scalar_alignment`, `gnat_encodings`, `type_annotate_only`, `optimize`, `GNAT_Mode`, and debug flags such as `Debug_Flag_Dot_R` and `Debug_Flag_Dot_KK`.

## Risks And Edge Cases

- The chunk begins at line 6973 inside the tail of `array_type_has_nonaliased_component`; the function body starts before the requested range.
- Record layout code is sensitive to field order. Special fields `_Parent`, `_Tag`, and `_Controller` are inserted in non-source order to preserve Ada runtime/layout expectations.
- Representation-clause fields may be pulled into synthetic REP records. Incorrect sorting, `DECL_CONTEXT`, or minimum-size handling can produce overlapping fields, wrong offsets, or mismatched debug info.
- Fields with self-referential or variable size are reordered or moved after aliased fields under specific conditions. This affects optimization, mutability, debug field order, and warnings.
- Variant layout is recursive and can flatten statically selected variants. The code must keep GNAT variant annotations, GCC qualified-union qualifiers, and substituted discriminants consistent.
- `annotate_value` intentionally returns `No_Uint`, `Uint_Minus_1`, or generated node references depending on expression support. Consumers must tolerate unsupported or intentionally abbreviated annotation.
- Atomic/full-access checks are conservative and target-dependent. Alignment promotion is capped unless full access requires stronger guarantees.
- Size validation treats object, type, field, component-size, zero-size, template-containing records, aliased objects, and fat pointers differently. Misusing `kind`, `component_p`, or `zero_ok` changes diagnostics and layout acceptance.
- `substitute_in_type` assumes replacement expressions contain placeholders and does not relayout copied aggregate types; it is safe only for formal substitution of size/field expressions.
- Debug-info behavior changes with `gnat_encodings`, `type_annotate_only`, and `debug_info_p`, so layouts and generated auxiliary types can differ between normal compilation and annotation/debug modes.
- `annotate_value` uses a static counter for dynamic values, so numbering depends on traversal order.

## Unresolved Cross-Chunk References

- The full context and callers of these helpers, especially the main `gnat_to_gnu_entity` cases for arrays, records, objects, subtypes, and packed arrays, are outside this chunk.
- The preceding definition of `array_type_has_nonaliased_component` starts before line 6973.
- Struct definitions for `attrib`, `subst_pair`, `variant_desc`, hashers such as `value_annotation_hasher`, and global cache declarations are outside the requested range.
- Many macros and helper functions used here are declared in Ada GCC interface headers or earlier chunks, not in this slice.
- The generated `gt-ada-decl.h` content included at the end is not visible here.
- Whole-file correctness requires merging this chunk with earlier declaration translation logic to identify exactly when each helper is invoked and which GNAT entity kinds reach each path.

