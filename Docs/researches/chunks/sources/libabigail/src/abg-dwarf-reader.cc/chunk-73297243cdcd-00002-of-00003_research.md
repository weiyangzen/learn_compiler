## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is DWARF-to-libabigail IR plumbing. It covers DWARF expression evaluation, DIE naming/pretty-printing, structural DIE comparison/canonicalization support, scope/import resolution, language mapping, and builders for translation units, namespaces, types, classes/unions/enums, functions, variables, arrays, references, pointers, and member pointers.

Important symbols and behavior:
- DWARF expression helpers: `op_is_arith_logic`, `op_is_control_flow`, `eval_quickly`, `eval_last_constant_dwarf_sub_expr`, `die_member_offset`, `die_location_address`, `die_virtual_function_index`.
- Bitfield layout handling: `read_and_convert_DW_at_bit_offset` converts obsolete `DW_AT_bit_offset` into `DW_AT_data_bit_offset`-style offsets, with endian-sensitive behavior.
- DIE name rendering: `die_qualified_type_name`, `die_type_name`, `die_qualified_decl_name`, `die_function_signature`, `die_class_or_enum_flat_representation`, `die_pretty_print_type`, `die_pretty_print_decl`.
- DIE comparison and canonicalization: `compare_dies`, `compare_as_type_dies`, `compare_as_decl_dies`, `try_canonical_die_comparison`, `return_comparison_result`, `propagate_canonical_type`, plus macros such as `ABG_RETURN`, `SET_RESULT_TO_FALSE`, and `RETURN_IF_COMPARISON_CYCLE_DETECTED`.
- Scope/import resolution: `get_parent_die`, `get_scope_die`, `get_scope_for_die`, `find_import_unit_point_before_die`, `find_import_unit_point_between_dies`.
- IR builders: `build_translation_unit_and_add_to_ir`, `build_namespace_decl_and_add_to_ir`, `build_type_decl`, `build_enum_type`, `add_or_update_class_type`, `add_or_update_union_type`, `build_qualified_type`, `build_pointer_type_def`, `build_reference_type`, `build_ptr_to_mbr_type`, `build_function_type`, `build_subrange_type`, `build_array_type`, `build_typedef_type`, `build_var_decl`, `build_function_decl`.
- Suppression gates: `function_is_suppressed`, `variable_is_suppressed`, `type_is_suppressed`, `get_opaque_version_of_type`.

Dependencies are heavy on elfutils/libdw (`Dwarf_Die`, `Dwarf_Op`, `dwarf_attr`, `dwarf_child`, `dwarf_siblingof`, `dwarf_dieoffset`, `dwarf_offdie`, `dwarf_getlocation`), DWARF constants (`DW_TAG_*`, `DW_AT_*`, `DW_OP_*`, `DW_LANG_*`), and libabigail IR types (`translation_unit`, `class_decl`, `union_decl`, `enum_type_decl`, `function_type`, `method_type`, `var_decl`, `array_type_def`, `qualified_type_def`, `elf_symbol`). The code also relies on reader-owned caches/maps for DIE-to-IR association, canonical DIE offsets, parent maps, import points, symbol lookup, suppression specs, and delayed canonicalization.

Integration role:
- This is a central conversion layer from raw DWARF DIEs into stable ABI IR.
- It decides which DIEs are ABI-relevant, resolves scopes and imported partial units, maps language and bounds semantics, builds type graphs, attaches ELF symbols, suppresses private/non-exported artifacts, and canonicalizes repeated or structurally equal types.
- The comparison engine supports canonicalization by structurally comparing DIEs while avoiding recursive cycles in aggregate/function/array types.

Visible risks and study notes:
- DWARF expression evaluation is intentionally partial. Unknown or unsupported ops are skipped by the evaluator, so offsets may be best-effort rather than complete.
- `op_is_arith_logic` handles `DW_OP_and` but does not set `result = true`, unlike other arithmetic/logical ops; that could prevent accumulator/`next_index` handling from matching the operation.
- `op_is_control_flow` appears to use the popped condition value as the `DW_OP_bra` jump offset rather than `op.number`; worth checking against DWARF semantics.
- `die_return_and_parm_names_from_fn_type_die` declares `first_parm` inside the child loop, so method parameter skipping may reset for each child.
- `build_or_get_var_decl_if_not_suppressed` increments `number_of_suppressed_variables` even on the “not suppressed” path; likely a statistics bug.
- Several paths use `ABG_ASSERT` for malformed DWARF assumptions, so debug builds may abort on unexpected producer output.
- Canonicalization depends on careful cache invalidation around recursive comparison cycles; `return_comparison_result` is the key function to study before changing comparison behavior.
