# Research: sources/binutils-gdb/gdb/dwarf2/call-site.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/call-site.h`
Purpose: declarations for representing DWARF `DW_TAG_call_site` metadata and call-site parameters. Important symbols: `call_site_target`, `call_site_parameter_kind`, `call_site_parameter`, `call_site`, and hashed set aliases `call_site_htab_t`. Dependencies: frame info, DWARF per-CU/per-objfile types, locexpr baton types, and `gdb::function_view`. Integration role: provides the data model for call-site-based features like entry-value reconstruction or tail-call handling. Risks/study notes: `call_site` uses a flexible array member for parameters, so allocation/layout is external; `call_site_target` can represent names, addresses, DWARF blocks, or address arrays, and `iterate_over_addresses` may throw `NO_ENTRY_VALUE_ERROR`.
