# Research: sources/binutils-gdb/gold/aarch64-reloc-property.cc

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gold/aarch64-reloc-property.cc`
Purpose: builds the AArch64 relocation metadata table used by gold and provides helper templates for relocation-range validation and bit extraction. It turns macro entries from `aarch64-reloc.def` into `AArch64_reloc_property` objects.

Important symbols/configuration: template `rvalue_checkup<L,U>`, template `rvalue_bit_select<L,U>`, helper class `Rvalue_bit_select_impl`, `AArch64_reloc_property` constructor, `AArch64_reloc_property_table` constructor, and `reloc_name_in_error_message`. Alignment requirements are encoded into upper bits of the `U` template parameter via `RL_CHECK_ALIGN*`.

Dependencies/integration: includes `gold.h`, `aarch64-reloc-property.h`, `aarch64.h`, `symtab.h`, and macro-expands `aarch64-reloc.def`. The resulting table is gold’s central source of relocation classification, implementation status, symbol-reference flags, and operand extraction rules.

Risks: `new` allocations in the table constructor are never freed here, implying process-lifetime ownership. The bit-packing convention for alignment in template parameter `U` is compact but non-obvious. `sprintf` into a fixed local buffer is bounded only by a small format/result assumption.

Study notes: the core design is “data-driven via macro file, executed through templates.” Understanding `ARD(...)` plus `code_to_array_index()` is the fastest route into AArch64 relocation handling.
