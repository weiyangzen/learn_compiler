# Research: sources/binutils-gdb/gold/dwarf_reader.h

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/dwarf_reader.h`
- Purpose: declares the DWARF reader framework used by gold for reloc-aware parsing of `.debug_*` sections and address-to-line lookup.
- Important symbols:
  - Core interfaces: `Elf_reloc_mapper`, `Dwarf_info_reader`, `Dwarf_line_info`.
  - DWARF data helpers: `Dwarf_abbrev_table`, `Dwarf_ranges_table`, `Dwarf_pubnames_table`, `Dwarf_die`, `Dwarf_range_list`.
  - Template specializations: `Sized_elf_reloc_mapper<size,big_endian>` and `Sized_dwarf_line_info<size,big_endian>`.
  - Data structures: `Dwarf_abbrev_table::Abbrev_code`, `Dwarf_die::Attribute_value`, `Offset_to_lineno_entry`.
- Dependencies: `<vector>`, `<map>`, `<sys/types.h>`, `elfcpp.h`, `elfcpp_swap.h`, `dwarf.h`, `reloc.h`.
- Integration role: exposes a layered parsing API:
  - low-level relocation mapping,
  - mid-level DWARF section/table readers,
  - high-level CU/TU traversal hooks,
  - independent addr2line service.
- Risks:
  - Many APIs return raw pointers and section-relative offsets, so callers must understand ownership and coordinate section indexes carefully.
  - The header encodes multiple size/endianness-dependent templates; availability depends on configure-generated `HAVE_TARGET_*` macros.
  - Some ordering/comparison structures, especially `Offset_to_lineno_entry::operator<`, are intentionally not total orderings in the semantic sense; readers should inspect usage before reusing them.
- Study notes:
  - Start from `Dwarf_info_reader` for CU/DIE traversal, and `Dwarf_line_info` for source-location queries.
  - This header defines the abstraction boundaries; the `.cc` file fills in nearly all parsing logic.
