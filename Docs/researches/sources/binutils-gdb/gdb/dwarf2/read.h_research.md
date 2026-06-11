# Research: sources/binutils-gdb/gdb/dwarf2/read.h

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/dwarf2/read.h`
- Purpose: central DWARF reader interface and state model for GDB’s DWARF2/3/4/5 pipeline, covering CU/TU metadata, per-BFD/shared state, per-objfile state, DIE-reading helpers, indexing hooks, and public lookup helpers.
- Important symbols: `dwarf2_per_cu` is the core persistent unit record; `signatured_type` extends it for `.debug_types`/type-unit handling; `dwarf2_per_bfd` owns shared DWARF sections, unit tables, DWO/DWP/DWZ resources, and index state; `dwarf2_per_objfile` owns objfile-local caches like `m_compunit_symtabs`, `m_dwarf2_cus`, `die_type_hash`, and read queues; `cutu_reader` is the main unit/DIE parser façade.
- Configuration/concurrency: many fields are atomic or `packed<>` to support concurrent indexing/reading without bitfield races; `all_units` ordering is explicitly important for `DW_FORM_ref_addr` resolution and binary search helpers; `scoped_remove_all_units` is failure cleanup for partially built unit tables.
- Dependencies: integrates with DWARF section abstractions, abbrev tables, DWO/DWZ machinery, index/cache implementations, GDB symtabs/types, and quick symbol APIs. Public helpers like `create_all_units`, `finalize_all_units`, `dwarf2_find_containing_unit`, and `dwarf2_fetch_die_type_sect_off` connect this header to the rest of the reader.
- Risks: state consistency is delicate. `length`, `unit_type`, language, section/offset, and address-size fields are lazily set and asserted for consistency; misuse can trip `gdb_assert`. Imported-unit graphs and skeleton/DWO direct reads add nontrivial identity/lifetime complexity.
- Study notes: understand object ownership split first: `per_bfd` = shareable section/index/unit metadata, `per_objfile` = local caches, `dwarf2_cu` = live expanded CU, `cutu_reader` = parser session. The TU path (`signatured_type`, `type_unit_group_key`, `reading_dwo_directly`) is the most specialized branch.
