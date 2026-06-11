# Research: sources/binutils-gdb/gdb/xml-support.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-support.h`
- Purpose: public API for GDB’s XML support layer.
- Important symbols: built-in XML fetch/xfer helpers, `xml_fetch_another`, `xml_process_xincludes`, parser callback types (`gdb_xml_attribute_handler`, element handlers), schema description structs (`gdb_xml_attribute`, `gdb_xml_element`), `gdb_xml_parse_quick`, numeric/enum helpers, and `xml_fetch_content_from_file`.
- Dependencies/integration: shared by XML consumers such as syscall and target-description parsing code.
- Risks: handlers return `void *` ownership consumed via `xfree`, so custom parsers must follow allocation conventions.
- Study notes: read this header first if studying how new XML-driven subsystems are added.
