# Research: sources/binutils-gdb/readline/readline/vi_mode.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/vi_mode.c`
- Purpose: vi emulation engine layered on top of the generic Readline editing primitives, including mode switches, operator-motion commands, redo, replace/overstrike, marks, searches, and word motions.
- Important symbols/config: `_rl_vi_last_command`, `_rl_vi_last_repeat`, `_rl_vi_last_motion`, `vi_insert_buffer`, `vi_replace_map`, `_rl_vimotion_cxt`, `_rl_vi_doing_insert`, `_rl_vi_redoing`, mark storage `vi_mark_chars[]`, and motion/textmod tables `vi_motion`/`vi_textmod`.
- Dependencies/integration: heavily depends on `text.c` editing commands, `undo.c` grouping, multibyte helpers, callback-mode state, and keymaps from `vi_keymap.c`. `rl_vi_movement_mode`/`rl_vi_insertion_mode` swap `_rl_keymap`.
- Risks: very stateful and branchy; redo logic depends on accurately capturing inserted/replaced text and last motion/search state; operator-motion flow temporarily appends a space to `rl_line_buffer` during motion evaluation; undo-group balancing is easy to break.
- Study notes: trace `rl_vi_change_to` or `rl_vi_delete_to` through `_rl_vimotion_cxt`, `rl_domove_motion_callback`, `_rl_vi_domove_motion_cleanup`, and `vidomove_dispatch`; that path explains most vi operator semantics.
