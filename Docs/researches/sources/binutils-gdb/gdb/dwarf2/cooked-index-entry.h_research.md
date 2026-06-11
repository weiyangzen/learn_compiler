# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-entry.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-entry.h`
Purpose: declares the cooked-index entry type and its flags. Important symbols: `cooked_index_flag_enum`, `cooked_index_full_name_enum`, `cooked_index_entry_ref`, and `cooked_index_entry` fields/methods including `matches`, `full_name`, `compare`, parent resolution, and `visit_defining_cus`. Dependencies: parent-map deferred addresses, symbol/domain flags, `quick-symbol` support, and per-CU types. Integration role: this is the unit stored in cooked-index shards, representing one nameable DWARF entity or synthesized companion entry. Risks/study notes: parent links may be deferred until finalization, language may be mutable when sourced from `.gdb_index`, and two entries can exist for one DIE when both source and linkage names are indexed.
