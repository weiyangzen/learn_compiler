# Research: sources/binutils-gdb/readline/readline/undo.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/undo.c`
- Purpose: undo-stack implementation for Readline line edits, including grouped operations and history-entry synchronization.
- Important symbols/config: `_rl_doing_an_undo`, `_rl_undo_group_level`, `rl_undo_list`, `alloc_undo_entry`, `rl_add_undo`, `rl_do_undo`, `rl_begin_undo_group`, `rl_end_undo_group`, `rl_modifying`, and `rl_revert_line`.
- Dependencies/integration: coupled to text editing (`rl_insert_text`, `rl_delete_text`, `rl_copy_text`), history state (`current_history`, `replace_history_entry`, `_hs_replace_history_data`), and vi/emacs commands that bracket edits with undo groups.
- Risks: undo nodes are also stored in history data, so pointer replacement/freeing logic is delicate; `rl_do_undo` has sentinel translation for `start/end == -1/-2`; caller bugs that mis-pair undo groups can leave inconsistent grouping semantics.
- Study notes: follow `rl_modifying` and `rl_do_undo` to see the intended inverse operations and how grouped edits become atomic for `u`/undo commands.
