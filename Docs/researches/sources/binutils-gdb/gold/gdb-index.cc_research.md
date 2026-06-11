# Research: sources/binutils-gdb/gold/gdb-index.cc

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gdb-index.cc`
- Purpose: builds the `.gdb_index` output section for fast GDB debug-name lookup by scanning DWARF info and optional pubnames/pubtypes tables.
- Important symbols/configuration: `gdb_index_version = 7`; fixed on-disk record sizes; `Gdb_hashtab<T>` open-addressing table; `mapped_index_string_hash`; `Gdb_index_info_reader`; `Gdb_index`.
- Dependencies: DWARF readers/types (`Dwarf_info_reader`, `Dwarf_die`, `Dwarf_range_list`, `Dwarf_pubnames_table`), output layer (`Output_file`, `Output_section_data`), demangler (`cplus_demangle_*`), global `parameters`.
- Integration role: scans `.debug_info`/`.debug_types`, records CU/TU metadata and address ranges, interns names into a string pool, deduplicates symbol entries via hash table, and writes final `.gdb_index` bytes in GDB’s expected layout.
- Risks: manual serialization and offset math are brittle; negative `cu_index_` encodes TUs and is later remapped during writeout. `guess_full_class_name` temporarily advances DWARF relocation state and must reset it correctly. Unsupported languages fall back with warning and early return. `cu_vector_offsets_` is allocated but not freed in visible destructor, suggesting a leak unless ownership is handled elsewhere.
- Study notes: the code strongly prefers `.debug_pubnames`/`.debug_pubtypes` when available for speed, and only falls back to DIE tree traversal when necessary. Declaration tracking exists to reconstruct qualified names through `DW_AT_specification` / `DW_AT_abstract_origin`.
