# Research: sources/binutils-gdb/readline/readline/text.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/text.c`
- Purpose: core line-editing engine for insertion, deletion, movement, case changes, transposition, char search, and mark/region state over `rl_line_buffer`.
- Important symbols/config: `rl_insert_text`, `rl_delete_text`, `_rl_replace_text`, `rl_replace_line`, `_rl_insert_char`, `_rl_overwrite_char`, `rl_insert`, movement commands, `pending_bytes`/`mbstate_t` for multibyte assembly, `TEXT_COUNT_MAX`, and static `mark_active`.
- Dependencies/integration: relies on global editor state (`rl_point`, `rl_end`, `rl_line_buffer`), undo support (`rl_add_undo`, undo groups), multibyte helpers from `rlmbutil.h`, redisplay/terminal helpers, and callback-mode plumbing for quoted insert and char search.
- Risks: many boundary-sensitive paths; `_rl_replace_text` passes `end + 1` into `rl_delete_text`, so callers must understand its inclusive end convention; multibyte pending-state handling plus `stored_count` is subtle; `rl_insert` may consume extra typeahead and then re-dispatch via `rl_execute_next`.
- Study notes: distinguish byte-oriented vs character-oriented movement APIs, and track how edit commands preserve undoability and mark correctness via `_rl_fix_point`/`_rl_fix_mark`.
