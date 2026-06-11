# Research: sources/elfutils/libdw/dwarf_nextcu.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_nextcu.c`
Implements unit-header iteration for `.debug_info` and legacy `.debug_types`, with `dwarf_next_unit`, `__libdw_next_unit`, and legacy `dwarf_nextcu`. Important outputs are next offset, header size, version, unit type, abbrev offset, address/offset size, and optional signature/sub-DIE offset. Integration role: this is the canonical raw-unit header parser; risks are version/type ambiguity, partial parsing for unknown unit types, and careful 32/64-bit length math.
