# Research: sources/binutils-gdb/readline/readline/kill.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/kill.c`
Purpose: manages the kill ring and implements kill/yank/yank-pop, history-argument yanking, and bracketed-paste helpers. Important symbols/configuration: static kill-ring state `rl_kill_ring`, `rl_kill_index`, `rl_kill_ring_length`, `rl_max_kills`, and command entry points like `rl_kill_text`, `rl_yank`, `rl_yank_pop`, `rl_yank_nth_arg`, `rl_yank_last_arg`, `rl_bracketed_paste_begin`, `_rl_bracketed_text`.

Dependencies/integration: uses core line-editing primitives, history extraction from `history_arg_extract()`, raw key reads from `input.c`, and mode/keymap state from readline internals. Risks/study notes: `rl_set_retained_kills()` is a stub that does not change retention, kill-ring ownership depends on command sequencing via `_rl_last_command_was_kill`, and bracketed-paste parsing mixes input consumption with macro recording and active-region updates.
