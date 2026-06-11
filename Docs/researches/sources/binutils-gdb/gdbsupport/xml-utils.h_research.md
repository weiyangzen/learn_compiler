# Research: sources/binutils-gdb/gdbsupport/xml-utils.h

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gdbsupport/xml-utils.h`
- Purpose: declares shared XML text escaping and XML-safe formatted append APIs.
- Important symbols/config: `xml_escape_text`, `xml_escape_text_append`, and `string_xml_appendf`; the latter is annotated with `ATTRIBUTE_PRINTF (2, 3)` for compile-time format checking.
- Integration role: presents a narrow utility surface for code emitting XML fragments without exposing parser dependencies.
- Risks/study notes: header comments document only a subset of supported specifiers; callers should treat `string_xml_appendf` as a constrained helper, not a drop-in `printf` replacement.
