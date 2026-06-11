# Research: sources/bpf-next/tools/perf/util/string.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/string.c`
- Purpose: misc string helpers for parsing sizes, glob/lazy matching, expression string generation, escape/quote-aware tokenization, and character replacement.
- Important symbols/config: exported constants `graph_dotted_line` and `dots`; matching core is `__match_glob()` with support for `*`, `?`, character classes, escaping, optional case folding, and lazy space skipping; other notable APIs are `perf_atoll()`, `strpbrk_esc()`, `strpbrk_esq()`, `strdup_esc()`, `strdup_esq()`, `hex()`, and `strreplace_chars()`.
- Dependencies/integration: used broadly by parsers and filter code (`strfilter.c` depends on `strglobmatch()`); includes Linux kernel/string/ctype helpers and libc allocation/formatting.
- Risks/study notes: `perf_atoll()` is strict about suffix case (`kb` vs `KB`). Escape/quote utilities mutate copied strings in place and have edge-case logic around doubled backslashes and unterminated quotes, so they are worth targeted tests.
