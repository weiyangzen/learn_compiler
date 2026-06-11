# Research: sources/binutils-gdb/gold/testsuite/retain_2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/retain_2.s`
- Purpose: fixture for retained `.preinit_array`, `.init_array`, and `.fini_array` sections, with and without `R`.
- Symbols/config: `%preinit_array`, `%init_array`, `%fini_array` section types, `_start`. Integration: checks that retained array sections produce expected dynamic entries. Risk/study: architecture-specific `.dc.a` width and array-section semantics matter.
