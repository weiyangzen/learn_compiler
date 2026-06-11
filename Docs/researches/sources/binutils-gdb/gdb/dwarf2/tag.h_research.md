# Research: sources/binutils-gdb/gdb/dwarf2/tag.h

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/dwarf2/tag.h`
- Purpose: inline classification helpers for DWARF tags, mainly for indexing and symbol-domain filtering.
- Important symbols: `tag_is_type` enumerates type-like tags; `tag_matches_domain` maps tags to GDB search domains, with language-sensitive behavior for struct/class/enum tags and some GDB index pseudo-tags.
- Dependencies: depends on DWARF tag constants, `domain_search_flags`, and `language` enums.
- Integration role: supports quick/full symbol lookup decisions, especially around search domain matching without expanding full DIE graphs.
- Risks: classification policy is opinionated. The “C++ tag hack” and `DW_TAG_imported_declaration` being forced into `TYPE_DOMAIN` reflect implementation compromises, not pure DWARF semantics.
- Study notes: if symbol lookup behavior looks surprising, this header is one of the first places to inspect.
