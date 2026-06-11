# Research: sources/binutils-gdb/readline/readline/histsearch.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/histsearch.c`
Purpose: provides anchored, substring, and optional pattern-based search over the in-memory history list. Important symbols/configuration: global `history_search_delimiter_chars`, internal `history_search_internal()`, public `history_search`, `history_search_prefix`, `history_search_pos`, and private `_hs_history_patsearch()` which adapts wildcard patterns for `fnmatch()`.

Dependencies/integration: reads `history_offset/history_length` and the raw list from `history.c`; `histexpand.c` uses these routines for `!string` and `!?string?` event expansion. Risks/study notes: searches are linear over entries and often linear within each line, pattern support is compile-time and mutates the effective search string by auto-prefixing/suffixing `*`, and all successful searches update global `history_offset` as a side effect.
