# Research: sources/elfutils/libdw/dwarf_bitoffset.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_bitoffset.c`
- Purpose: returns `DW_AT_bit_offset`.
- Important symbols: versioned `dwarf_bitoffset`.
- Dependencies: `dwarf_attr_integrate`, `dwarf_formudata`.
- Integration role: small typed accessor.
- Risks: deprecated DWARF attribute still surfaced; same `-1` ambiguity as similar helpers.
- Study notes: no extra validation beyond unsigned extraction.
