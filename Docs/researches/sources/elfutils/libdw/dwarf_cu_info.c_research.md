# Research: sources/elfutils/libdw/dwarf_cu_info.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_cu_info.c`
- Purpose: reports CU metadata and key DIEs (`cudie`, `subdie`) with version/type validation.
- Important symbols: `dwarf_cu_info`.
- Dependencies: `libdwP.h`, `__libdw_find_split_unit`, `CUDIE`, `SUBDIE`.
- Integration role: richer metadata query than `dwarf_cu_die`, especially for type and skeleton units.
- Risks: only versions 2..5 and expected unit types are accepted for DIE materialization; skeleton split-unit resolution may fail and yields zeroed `subdie`.
- Study notes: `subdie` returns the true type DIE for type units and the associated split CU DIE for skeletons.
