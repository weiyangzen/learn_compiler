# Research: sources/bpf-next/lib/tests/string_helpers_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/string_helpers_kunit.c`
- Purpose: tests `string_helpers` APIs for escaping/unescaping, human-readable size formatting, and ASCII case conversion.
- Important symbols: `test_string_unescape()`, `test_string_escape()`, `test_string_find_match()`, `string_get_size` harness macros, `test_upper_lower()`, large static expectation tables `strings`, `escape0`, `escape1`, `strings_upper`, `strings_lower`.
- Dependencies/config: KUnit, `linux/string_helpers.h`, random helper for one inplace-unescape flag selection.
- Integration role: compares exact transformed buffers and lengths for many flag combinations (`UNESCAPE_*`, `ESCAPE_*`), checks overflow-length reporting when output buffer is `NULL`, validates `string_get_size()` variants with and without spaces/“B”, and verifies `string_upper/lower`.
- Risks/study notes: escape coverage is table-driven and dense; correctness depends on subtle flag interactions like `ESCAPE_APPEND`, `ESCAPE_NA/NAP`, and octal-vs-hex priority, so this file is a good map of intended semantics.
