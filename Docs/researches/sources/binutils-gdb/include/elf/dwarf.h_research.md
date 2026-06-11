# Research: sources/binutils-gdb/include/elf/dwarf.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/dwarf.h`
Purpose: legacy DWARF constant header defining early DWARF tag/form/attribute/opcode/type/language enums plus GNU extensions. Important symbols include `enum dwarf_tag`, `dwarf_form`, `dwarf_attribute`, `dwarf_location_atom`, `dwarf_fundamental_type`, `dwarf_type_modifier`, `FMT_CODE`, and `dwarf_source_language`. Dependencies/integration: standalone constants shared by GCC and BFD, not tied to ELF relocation macros. Risks/study notes: this is not modern DWARF5-style naming; many encoded attribute values combine base code with form bits, so code must treat them as packed constants rather than separate enums.
