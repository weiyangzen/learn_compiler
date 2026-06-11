# Research: sources/binutils-gdb/gdb/dwarf2/index-write.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-write.h`
- Purpose: public declaration for DWARF index file generation.
- Important symbols:
  - `write_dwarf_index(dwarf2_per_bfd *, const char *dir, const char *basename, const char *dwz_basename, dw_index_kind index_kind)`.
- Dependencies: `dwarf2/read.h` for `dwarf2_per_bfd`, `dwarf2/public.h` for `dw_index_kind`.
- Integration role: used by cache code and the CLI command implementation to materialize on-disk index artifacts.
- Risks: the API expects basename-only naming inputs and a valid output directory; validation happens in the implementation, not at the type boundary.
- Study notes: `dw_index_kind` is the only format selector; the writer decides suffixes internally.
