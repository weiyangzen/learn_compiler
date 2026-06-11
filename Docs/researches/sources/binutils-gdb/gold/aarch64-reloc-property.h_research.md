# Research: sources/binutils-gdb/gold/aarch64-reloc-property.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gold/aarch64-reloc-property.h`
Purpose: declares relocation metadata classes for AArch64 in gold. It defines the schema for each relocation and the lookup table interface.

Important symbols/configuration: class `AArch64_reloc_property` with enums `Reloc_type`, `Reloc_class`, `Reloc_inst`; function-pointer typedefs `rvalue_checkup_func_p` and `rvalue_bit_select_func`; class `AArch64_reloc_property_table` with `get_reloc_property`, `get_implemented_static_reloc_property`, `reloc_name_in_error_message`, and `code_to_array_index`. `Property_table_size` is fixed at 300.

Dependencies/integration: includes `<vector>`, `<string>`, and `"aarch64.h"`. It is consumed by the `.cc` file and likely by relocation-application logic elsewhere in gold.

Risks: several fields (`size_`, `align_`, `is_deprecated_`, `checks_overflow_`) exist but are not initialized in the visible constructor, so their real use must be verified elsewhere before trusting them. `code_to_array_index` calls `gold_error` on invalid codes but still computes a return path, so callers likely depend on external error handling discipline.

Study notes: `group_index` and `reference_flags` are especially relevant for grouped relocations and symbol-reference semantics. The mapping compresses sparse ELF relocation code ranges into a compact table index space.
