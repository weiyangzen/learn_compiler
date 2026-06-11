# Research: sources/binutils-gdb/gdb/unittests/xml-utils-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/xml-utils-selftests.c`
- Purpose: tests XML escaping helpers for text conversion and append-in-place behavior.
- Important symbols: `xml_escape_text`, `xml_escape_text_append`, expected replacements for `<`, `>`, `&`, `'`, `"` .
- Dependencies: `gdbsupport/xml-utils.h`, `gdbsupport/selftest.h`.
- Integration role: validates safe XML text emission used by XML-producing code paths.
- Risks/study notes: coverage is focused on text-node escaping, not attribute serialization or broader XML generation rules.
