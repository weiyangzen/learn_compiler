# Research: sources/binutils-gdb/gdb/dwarf2/read-gdb-index.c

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/read-gdb-index.c`
- Purpose: reads legacy/current `.gdb_index` into cooked-index structures, builds CU/TU/unit tables, reconstructs symbol entries, creates address maps, extracts “main” shortcut metadata, and starts async index finalization.
- Important symbols/configuration: `use_deprecated_index_sections`; classes `dwarf2_gdb_index`, `cooked_gdb_index`, `offset_view`, `mapped_gdb_index`, `gdb_index_worker`; parsers/helpers `read_gdb_index_from_buffer`, `create_cus_from_gdb_index`, `create_signatured_type_table_from_gdb_index`, `create_addrmap_from_gdb_index`, `mapped_gdb_index::build_name_components`, `set_main_name`; top-level `dwarf2_read_gdb_index`.
- Dependencies: depends on index-common macros (`GDB_INDEX_*` extractors), DWZ, cooked index, unit allocation/finalization, CP name splitting, address maps, complaint/warning infrastructure, and CLI set/show registration.
- Integration role: alternative quick-symbol backend to `.debug_names`; converts a packed `.gdb_index` constant-pool/symbol-table format into cooked-index entries searched by normal quick-symbol code.
- Risks: version-sensitive parsing (`7..9` accepted); name-component reconstruction is heuristic and language-dependent, especially for Ada/C++; address ranges must be non-overlapping and section-contained or the entire index is rejected; older gold/gdb producer quirks are partially tolerated.
- Study notes: unlike `.debug_names`, this format stores less semantic detail, so `build_name_components` synthesizes hierarchy from symbol names. The `shortcut_table` is a version-9 optimization solely for recognizing `main`.
