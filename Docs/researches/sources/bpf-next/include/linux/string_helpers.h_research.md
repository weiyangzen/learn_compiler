# Research: sources/bpf-next/include/linux/string_helpers.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/string_helpers.h`
Purpose: higher-level string utilities around formatting, escaping, quoting, parsing integer arrays, case conversion, and generated string arrays. Important symbols/config: `enum string_size_units`, `string_get_size()`, `string_escape_mem()`, `string_unescape()`, `string_upper/lower()`, `kstrdup_quotable*()`, `kasprintf_strarray()`, and managed `devm_kasprintf_strarray()`. Dependencies/integration: builds on `string.h`, `string_choices.h`, `ctype.h`, and bit helpers; used where generic libc-like primitives are insufficient. Risks/study notes: escape/unescape flags are combinable bitmasks and easy to misapply; in-place unescape mutates the buffer; array-returning helpers imply ownership and freeing discipline.
