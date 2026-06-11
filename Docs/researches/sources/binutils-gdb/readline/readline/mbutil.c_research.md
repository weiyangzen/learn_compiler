# Research: sources/binutils-gdb/readline/readline/mbutil.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/mbutil.c`
Purpose: shared multibyte/UTF-8 utility layer for readline and history, handling byte/character boundary discovery, width-aware motion, and locale-sensitive decoding. Important symbols/configuration: globals `rl_byte_oriented` and `_rl_utf8locale`, UTF-8 parser helpers, and public-ish internals `_rl_get_char_len`, `_rl_adjust_point`, `_rl_compare_chars`, `_rl_char_value`, `_rl_find_next_mbchar`, `_rl_find_prev_mbchar`.

Dependencies/integration: used by history expansion/tokenization, input reading, incremental search, and other editing commands that need character-aware indexing. Risks/study notes: invalid sequences usually fall back to byte-wise behavior, global locale flags make behavior process-wide, and there are parallel UTF-8-specific and generic `mbrlen/mbtowc` paths that must stay semantically aligned.
