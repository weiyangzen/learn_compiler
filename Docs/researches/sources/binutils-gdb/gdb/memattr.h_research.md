# Research: sources/binutils-gdb/gdb/memattr.h

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/memattr.h`
- Purpose: defines memory-region attribute types shared by memory-map parsing and access logic.
- Important symbols: `mem_access_mode` (`MEM_NONE`, `MEM_RW`, `MEM_RO`, `MEM_WO`, `MEM_FLASH`), `mem_access_width`, `mem_attrib` with `unknown()` factory, and `mem_region` with range, enabled state, numbering, and attributes.
- API: `lookup_mem_region` queries effective policy for an address; `invalidate_target_mem_regions` clears cached target maps.
- Integration role: common schema used by CLI memory-region commands, target memory maps, and memory-access enforcement.
- Risks: `hi == 0` means “infinity”; consumers must handle that sentinel consistently.
- Study notes: `mem_region`’s ordering is by `lo` only, matching insertion/sort logic in `memattr.c`.
