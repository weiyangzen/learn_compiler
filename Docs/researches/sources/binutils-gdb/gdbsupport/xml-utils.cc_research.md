# Research: sources/binutils-gdb/gdbsupport/xml-utils.cc

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gdbsupport/xml-utils.cc`
- Purpose: implements XML escaping helpers and a limited XML-safe formatted append routine.
- Important symbols/config: `xml_escape_text` returns a new escaped string; `xml_escape_text_append` replaces `'`, `"`, `&`, `<`, `>` with XML entities; `string_xml_appendf` scans a format string, converts supported numeric/string specifiers, and XML-escapes substituted text before appending.
- Dependencies/integration: implementation depends on declarations from `xml-utils.h`, uses varargs and `sprintf`, and supports `%s`, `%d`, `%u`, `%x`, `%o`, plus `long`/`long long` integer forms.
- Risks/study notes: formatting support is intentionally incomplete, unsupported specifiers silently fall back to copying the original format tail, and fixed `char buf[32]` assumes supported integer conversions fit.
