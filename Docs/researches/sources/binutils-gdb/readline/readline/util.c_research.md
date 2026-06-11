# Research: sources/binutils-gdb/readline/readline/util.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/util.c`
- Purpose: shared utility layer: word-classification helpers, abort/reset logic, buffer growth, simple tilde expansion command, string helpers, debug tracing, and optional Linux tty-audit emission.
- Important symbols/config: `_rl_allow_pathname_alphabetic_chars`, `rl_alphabetic`, `_rl_abort_internal`, `rl_copy_text`, `rl_extend_line_buffer`, `rl_tilde_expand`, `_rl_strindex`, `_rl_strnicmp/_rl_stricmp`, `rl_free`, and debug `_rl_trace/_rl_tropen`.
- Dependencies/integration: uses longjmp state (`_rl_top_level`), multibyte helpers, tilde expansion API, `xrealloc`, redisplay, and optionally `libaudit`/netlink when tty audit support is enabled.
- Risks: `rl_tilde_expand` tokenizes only on whitespace, so it is simpler than shell parsing; `rl_extend_line_buffer` mutates the global line buffer and then calls `_rl_set_the_line`; optional audit code silently drops failures and must respect kernel audit message size limits.
- Study notes: this file is a grab bag, but `rl_copy_text`, `rl_extend_line_buffer`, and `_rl_abort_internal` are the most structurally important helpers reused across the editor.
