# Research: sources/binutils-gdb/gdb/xml-tdesc.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-tdesc.c`
- Purpose: parses XML target descriptions into `target_desc` objects, including XInclude expansion, architecture/OSABI parsing, feature/register/type construction, and description caching.
- Important symbols: `xml_cache` interns parsed descriptions by fully expanded XML text; `tdesc_parsing_data` tracks current feature/type and next implicit regnum; handlers populate architecture, osabi, compatible arches, registers, structs/unions/flags/enums/vectors, and bitfields; `file_read_description_xml`, `target_read_description_xml`, `target_fetch_description_xml`, and `string_read_description_xml` are the main entry points.
- Dependencies/integration: depends on `xml-support`, target-description builders, BFD arch lookup, OSABI conversion, and target object `TARGET_OBJECT_AVAILABLE_FEATURES`.
- Risks: strict size caps (`MAX_FIELD_SIZE`, `MAX_VECTOR_SIZE`) and explicit bitfield validation reject malformed or overly large descriptions; caching by expanded-text identity means semantically equivalent but text-different descriptions are distinct.
- Study notes: this is the reference implementation for how GDB turns XML schemas into runtime architectural metadata.
