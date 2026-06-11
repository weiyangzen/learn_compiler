# Research: sources/binutils-gdb/gdb/dwarf2/read-debug-names.c

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/read-debug-names.c`
- Purpose: ingests DWARF-5 `.debug_names` into GDB’s cooked index format, including CU/TU validation, foreign type-unit placeholders, parent resolution, addrmap installation from `.debug_aranges`, and background finalization.
- Important symbols/configuration: `dwarf2_debug_names_index`, `debug_names_index`, `mapped_debug_names_reader`; scan pipeline `scan_one_entry`, `scan_entries`, `scan_all_names`; validators `build_and_check_cu_list_from_debug_names`, `build_and_check_tu_list_from_debug_names`, `create_foreign_type_units_from_debug_names`; parser `read_debug_names_from_section`; top-level `dwarf2_read_debug_names`.
- Dependencies: uses cooked-index worker/shard machinery, DWARF unit lookup, `.debug_aranges`, DWZ support, thread pool, abbreviation/form decoding, language mapping, and `read_indirect_string_at_offset`.
- Integration role: one of GDB’s “quick symbol” backends. It converts an on-disk names index into cooked-index shards and then hands them to `per_bfd->start_reading`.
- Risks: only accepts GDB-produced augmentation strings (`GDB2`/`GDB3`); rejects generic producer `.debug_names`; parent resolution semantics differ between augmentations; CU/TU tables must exactly match already discovered units; bad forms or entry-pool references produce complaints and partial loss.
- Study notes: the core data model is “name table entry -> one or more cooked_index_entry objects”. `GDB2` parent resolution is heuristic by language/name-table slot; `GDB3` is cleaner because parent is an entry-pool offset.
