# Research: sources/binutils-gdb/gdb/dwarf2/read-gdb-index.h

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/read-gdb-index.h`
- Purpose: declarations and small constants for `.gdb_index` ingestion.
- Important symbols/configuration: pseudo-tags `DW_TAG_GDB_INDEX_OTHER`, `DW_TAG_GDB_INDEX_TYPE`; callback typedefs `get_gdb_index_contents_ftype`, `get_gdb_index_contents_dwz_ftype`; `dwarf2_read_gdb_index`.
- Dependencies: uses `gdbsupport/function-view.h`; forward-declares `dwarf2_per_bfd`, `dwarf2_per_objfile`, `dwz_file`, `objfile`.
- Integration role: abstracts how the caller supplies raw `.gdb_index` bytes from main objfile and DWZ file, while exposing the single reader entrypoint.
- Risks: pseudo-tags are internal protocol between this reader and cooked-index matching logic; misuse outside this path would blur domain distinctions.
- Study notes: these constants exist because `.gdb_index` collapses symbol categories more aggressively than full DWARF, so the reader must reintroduce enough structure for GDB lookup semantics.
