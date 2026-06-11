# Research: sources/binutils-gdb/gdb/xml-support.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-support.c`
- Purpose: shared XML parsing/runtime support for GDB, built around Expat plus built-in DTD/XML assets and XInclude expansion.
- Important symbols: `gdb_xml_parser` wraps Expat with element/attribute/body handling, error capture, and optional DTD use; `gdb_xml_parse_quick` is the main convenience entry point; `gdb_xml_parse_attr_ulongest` and `gdb_xml_parse_attr_enum` are reusable attribute parsers; `xml_process_xincludes` expands `<xi:include>` recursively with `MAX_XINCLUDE_DEPTH`; `fetch_xml_builtin` and `xml_builtin_xfer_partial` serve compiled-in XML; `xml_fetch_content_from_file` slurps external XML files.
- Dependencies/integration: depends on Expat when `HAVE_LIBEXPAT` is enabled; otherwise only built-in fetch helpers and file-loading remain. Used by syscall XML, target-description XML, and any built-in DTD consumers.
- Risks: parser behavior is schema-lite and table-driven, so callers must define correct `gdb_xml_element`/`gdb_xml_attribute` trees; XInclude expansion deliberately rewrites document structure and suppresses nested doctypes/XML declarations; deep include loops are capped but still warning-driven.
- Study notes: this is the XML substrate for the whole GDB tree. The most important abstractions are the callback tables and the two-phase “expand includes, then parse” flow.
