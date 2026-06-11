# Research: sources/binutils-gdb/binutils/dwarf.h

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/dwarf.h`
- Purpose: central Binutils DWARF support header for parsed section headers, DIE-derived type models, debug-section registry, and cross-file globals/APIs used by DWARF readers/displays.
- Important symbols: `DWARF2_Internal_*` structs mirror `.debug_line`, `.debug_info`, `.debug_pubnames`, `.debug_aranges`; `generic_type` plus `base_type`/`type_def`/`enum_type`/`tab_type`/`member_parent`/`type_ptr`/`type_ref`/`variable_type` model selected DIEs; `debug_info` tracks CU-scoped bases and loc/range tables.
- Configuration/integration: `enum dwarf_section_display_enum` explicitly must stay in the same order as `debug_displays[]`; `struct dwarf_section` abstracts compressed/uncompressed/XCOFF names and relocation metadata; many `extern int do_debug_*` flags drive section-selection behavior elsewhere.
- Dependencies: includes `dwarf2.h` for `enum dwarf_unit_type`; assumes `bfd` types, `bool`, `error`, `_()`, `read_leb128`, allocator helpers, relocation callback `reloc_at`, and separate-debug-file plumbing are provided by clients/other translation units.
- Risks: header embeds a lot of global mutable state; type-linking uses DIE offsets plus `linked`/`displayed` booleans to avoid infinite recursion, so incorrect lifecycle handling can create loops or incomplete renders; LEB macros mutate `start` and rely on implicit variable types/casts.
- Study notes: `ptr_die_offset` fields are the deferred-link mechanism for DIE cross references; `variable_type` captures `DW_AT_location` only for `DW_OP_addr`; `report_leb_status` interprets bit 0 as EOF and bit 1 as overflow.
