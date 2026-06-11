# Research: sources/binutils-gdb/gdb/xml-builtin.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-builtin.h`
- Purpose: declaration for generated compiled-in XML documents.
- Important symbols: `extern const char *const xml_builtin[][2];` maps built-in filename to document text.
- Dependencies/integration: used by XML support to resolve built-in DTDs and XML payloads without filesystem access.
- Risks: correctness depends on generated `xml-builtin.c`.
- Study notes: tiny bridge between generated data and parser code.
