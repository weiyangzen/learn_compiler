## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is the tail of DWARF DIE-to-IR construction plus public reader and ELF-symbol lookup entry points for libabigail’s DWARF frontend.

Purpose: it maps supported DWARF tags into libabigail IR declarations/types, attaches them to scopes, canonicalizes types, records DIE associations, and exposes helpers to create/reset readers and inspect ELF symbol tables.

Important symbols and behavior:
- `build_ir_node_from_die(...)` dispatches on `DW_TAG_*` and builds IR for base types, typedefs, pointer/reference/member-pointer types, qualified types, enums, classes/structs, unions, function types, arrays, subranges, namespaces/modules, variables, members, subprograms, and inlined subroutines.
- Type builders include `build_type_decl`, `build_typedef_type`, `build_pointer_type_def`, `build_reference_type`, `build_ptr_to_mbr_type`, `build_qualified_type`, `build_enum_type`, `add_or_update_class_type`, `add_or_update_union_type`, `build_function_type`, `build_array_type`, and `build_subrange_type`.
- Scope and integration helpers include `add_decl_to_scope`, `get_scope_for_die`, `rdr.cur_transl_unit()->get_global_scope()`, `rdr.global_scope()`, `rdr.scope_stack()`, and `rdr.associate_die_to_decl/type`.
- Canonicalization is triggered through `maybe_canonicalize_type` or `rdr.schedule_type_for_late_canonicalization`.
- Suppression/opacity is handled for enum/class/struct/union types via `type_is_suppressed`, `get_opaque_version_of_type`, and declaration-only scheduling through `rdr.maybe_schedule_decl_only_type_for_resolution`.
- Public-interface reachability is recorded when `rdr.load_all_types()` and `called_from_public_decl` are true, via `abi_corpus->record_type_as_reachable_from_public_interfaces`.

Special type helpers:
- `build_ir_node_for_void_type(reader&)`
- `build_ir_node_for_void_pointer_type(reader&)`
- `build_ir_node_for_variadic_parameter_type(reader&)`

These reuse canonical environment-owned builtin types, add their declarations to the current translation unit global scope if needed, and schedule late canonicalization.

Function and variable handling:
- Variables/members use `build_or_get_var_decl_if_not_suppressed`; static data members and exported/undefined globals are added to scope, associated with DIEs, and tracked through exported/undefined declaration lists.
- Subprograms skip artificial DIEs, handle `DW_AT_abstract_origin`, member-function linkage-name lookup, clone handling, suppression/drop checks, scope insertion, member-function finalization, exported/undefined tracking, and function-type canonicalization.
- Virtual member functions are deliberately not added to exported declarations here; comments say this happens after canonicalizing the parent type.

Reader/ELF API entry points:
- `create_reader(...)` wraps `reader::create(...)` and returns an `elf_based_reader_sptr`.
- `reset_reader(...)` dynamic-casts to concrete `reader&` and reinitializes it.
- `read_corpus_from_elf(...)` creates a DWARF reader and calls `read_corpus(status)`.
- `lookup_symbol_from_elf(...)` and `lookup_public_function_symbol_from_elf(...)` open an ELF file with libelf, delegate to overloads taking `Elf*`, then close resources.

Dependencies visible here:
- DWARF tags and attributes: `DW_TAG_*`, `DW_AT_specification`, `DW_AT_abstract_origin`.
- libelf/POSIX APIs: `elf_version`, `open`, `fstat`, `elf_begin`, `elf_end`, `close`, `Elf`.
- libabigail IR types: `decl_base_sptr`, `type_base_sptr`, `class_decl_sptr`, `union_decl_sptr`, `function_decl_sptr`, `var_decl_sptr`, `corpus_sptr`, `environment`, `corpus`.
- Reader state caches and work queues: DIE associations, scope stack, exported/undefined declaration tracking, late canonicalization, declaration-only type resolution.

Risks and study notes:
- Several early returns on file/ELF errors leak `fd` in the lookup helpers after successful `open` if `fstat` or `elf_begin` fails.
- The main dispatcher relies heavily on side effects: adding to scopes, associating DIEs, scheduling canonicalization, and updating exported/undefined lists.
- `ABG_ASSERT_NOT_REACHED` marks tags expected to be handled elsewhere, notably compile units, formal parameters, partial/imported units.
- Suppressed private opaque types are substituted with visible opaque declarations when available; this is important for ABI surface stability.
- The overload taking only `die` recomputes effective publicness before resolving scope, but passes the original `called_from_public_decl` into the deeper builder. This distinction matters for avoiding unnecessary type emission while still finding correct scopes.
