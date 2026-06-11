# Research: sources/elfutils/tests/cu-dwp-section-info.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/cu-dwp-section-info.c`
Purpose: CLI probe for `dwarf_cu_dwp_section_info`, printing split-DWARF package section offsets and sizes per CU. Important symbols: `dwarf_get_units`, `SECTION_INFO` macro, `DW_SECT_*` selectors. Dependencies/integration: `libdw`, fd-based DWARF open, DWP-capable debug inputs; risk is immediate process exit on first unusable file. Study note: useful for understanding elfutils’ packaged-DWARF section mapping surface.
