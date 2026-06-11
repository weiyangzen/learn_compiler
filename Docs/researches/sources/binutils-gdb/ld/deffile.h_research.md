# Research: sources/binutils-gdb/ld/deffile.h

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/deffile.h`
Purpose: Public data model and API for `.DEF` parsing, covering PE/Windows-style exports, imports, sections, stack/heap, versioning, and exclude-symbol directives. Important symbols: `def_file`, `def_file_export`, `def_file_import`, `def_file_module`, `def_file_section`, plus constructors/mutators like `def_file_parse`, `def_file_add_export`, `def_file_add_import[_from|_at]`, and `def_get_module`. Dependencies/integration: depends on BFD types like `bfd_vma` and on a parser/implementation elsewhere; this header defines the ABI expected by PE/DEF handling code. Risks/study: many fields allow sentinel values (`NULL`, `-1`, zero ordinal), so callers must distinguish “unspecified” from actual zero-like values; `name[1]` in `def_file_module` is the classic flexible-array idiom to note.
