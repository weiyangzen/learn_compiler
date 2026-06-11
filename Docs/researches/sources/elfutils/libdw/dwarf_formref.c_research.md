# Research: sources/elfutils/libdw/dwarf_formref.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_formref.c`
- Purpose: decodes local reference-form attributes into offsets, with an internal helper reused elsewhere.
- Important symbols: `__libdw_formref`, public deprecated `dwarf_formref`.
- Dependencies: CU bounds, raw readers, LEB decoders.
- Integration role: offset-only half of reference handling; absolute/supplementary/signature references are deferred to `dwarf_formref_die`.
- Risks: several legal DWARF reference forms intentionally error here (`ref_addr`, `ref_sig8`, alt/sup refs), which callers must understand.
- Study notes: returns CU-relative offsets for `ref1/ref2/ref4/ref8/ref_udata`.
