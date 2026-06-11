# Research: sources/binutils-gdb/gold/gdb-index.h

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gdb-index.h`
- Purpose: declarations for `.gdb_index` construction and storage.
- Important symbols/configuration: `Gdb_index` derives from `Output_section_data`; nested records `Comp_unit`, `Type_unit`, `Per_cu_range_list`, `Gdb_symbol`; `Cu_vector`; pubname offset maps.
- Dependencies: `gold.h`, `output.h`, `mapfile.h`, `stringpool.h`, plus forward declarations for DWARF helpers and `Relobj`.
- Integration role: provides the linker-facing API `scan_debug_info`, `add_comp_unit`, `add_type_unit`, `add_address_range_list`, `add_symbol`, and the output hooks `update_data_size`, `do_write`, `do_print_to_mapfile`.
- Risks: ownership is manual for several heap objects (`pubnames_table_`, `pubtypes_table_`, `gdb_symtab_`, `cu_vector_list_`, `cu_vector_offsets_`, `ranges` pointees); correctness depends on destructor completeness and unseen callers.
- Study notes: pubname/pubtype caching is keyed by both object pointer and statement-list offset to avoid rereading equivalent debug tables across related CUs/TUs.
