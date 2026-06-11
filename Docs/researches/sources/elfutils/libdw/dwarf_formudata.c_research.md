# Research: sources/elfutils/libdw/dwarf_formudata.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_formudata.c`
- Purpose: decodes unsigned constants and section-offset-class forms; also provides internal `__libdw_formptr` for converting section-pointer attributes into section-relative offsets.
- Important symbols: `__libdw_formptr`, `dwarf_formudata`.
- Dependencies: many section-base helpers (`__libdw_cu_ranges_base`, `.debug_loc*`, `.debug_rnglists`, `.debug_addr`, `.debug_str_offsets`), `dwarf_formudata` recursion for some forms.
- Integration role: one of the most central DWARF form decoders; handles both plain constants and semantic pointer-like attributes.
- Risks: behavior depends on attribute code as well as form, especially for `data4/data8/sec_offset`; split-DWARF GNU DebugFission compatibility path for ranges is subtle; malformed section bases become hard failures.
- Study notes: this function is where form classes are effectively reinterpreted into libdw semantics such as loclist/rnglist/macptr/lineptr/addrptr/stroffsetsptr.
