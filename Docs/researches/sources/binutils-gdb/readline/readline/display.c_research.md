# Research: sources/binutils-gdb/readline/readline/display.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/display.c`
Purpose: core Readline redisplay engine. It expands prompts, builds the next rendered line, diffs it against the current screen image, and emits minimal terminal updates.

Important symbols/configuration:
- `struct line_state`, `line_state_visible`, `line_state_invisible`: double-buffered rendered state.
- Prompt state: `local_prompt`, `local_prompt_prefix`, `prompt_visible_length`, `prompt_physical_chars`, `prompt_last_invisible`, `local_prompt_newlines`.
- Cursor/display state: `_rl_last_c_pos`, `_rl_last_v_pos`, `_rl_vis_botlin`, `wrap_offset`, `visible_wrap_offset`.
- Major entry points: `rl_redisplay`, `rl_expand_prompt`, `_rl_strip_prompt`, `rl_on_new_line`, `rl_forced_update_display`, `_rl_redisplay_after_sigwinch`.
- Terminal update helpers: `update_line`, `_rl_move_cursor_relative`, `_rl_move_vert`, `_rl_clear_to_eol`, `open_some_spaces`, `delete_chars`.
- Multibyte path is gated by `HANDLE_MULTIBYTE`; prompt invisibility markers are `RL_PROMPT_START_IGNORE`/`RL_PROMPT_END_IGNORE`.

Dependencies:
- Internal Readline headers: `rldefs.h`, `rlmbutil.h`, `tcap.h`, `readline.h`, `history.h`, `rlprivate.h`, `xmalloc.h`.
- Terminal capability globals/functions such as `_rl_term_up`, `_rl_term_IC`, `_rl_output_some_chars`, `tputs`.
- Global editing state: `rl_prompt`, `rl_line_buffer`, `rl_point`, `rl_end`, `rl_mark`, history/undo state.

Integration role:
- This is the bridge between logical editing state and physical terminal I/O.
- Prompt expansion feeds redisplay and message/echo-area features.
- History mark highlighting, active region highlighting, horizontal scrolling, wrapping, SIGWINCH recovery, and final line cleanup all converge here.

Risks:
- Extremely stateful; many globals must remain mutually consistent.
- `_rl_last_c_pos` means different things in byte vs multibyte modes, which drives many compensating branches.
- Prompt invisible-character accounting is subtle and spread across `expand_prompt`, `rl_redisplay`, `update_line`, and `_rl_move_cursor_relative`.
- Heavy macro use (`WRAP_OFFSET`, `VIS_LINE`, `CHECK_LPOS`) obscures invariants.
- Several legacy/platform branches (`__DJGPP__`, `__MSDOS__`, termcap capability checks) increase test surface.

Study notes:
- Read in order: prompt expansion (`expand_prompt`/`rl_expand_prompt`) -> line construction in `rl_redisplay` -> diff/update logic in `update_line`.
- The visible/invisible buffers are rendered byte buffers plus parallel “face” buffers for standout highlighting.
- Quick redisplay is an optimization for simple single-line updates; it is explicitly disabled when wrapping complicates correctness.
