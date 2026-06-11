# Research: sources/binutils-gdb/readline/readline/macro.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/macro.c`
Purpose: implements keyboard macro definition, nesting, execution, and inspection. Important symbols/configuration: global `rl_executing_macro`, builders `current_macro/current_macro_size/current_macro_index`, nested stack `saved_macro`, `MAX_MACRO_LEVEL`, and entry points such as `_rl_with_macro_input`, `_rl_next_macro_key`, `rl_start_kbd_macro`, `rl_end_kbd_macro`, `rl_call_last_kbd_macro`.

Dependencies/integration: feeds directly into `rl_read_key()` in `input.c`, records keys during command execution, and uses RL state flags to distinguish macro definition from macro playback. Risks/study notes: nesting-depth protection checks `macro_level > MAX_MACRO_LEVEL` before incrementing, so the effective maximum is worth validating; ownership is internal and recursive/mutually nested macros can still create hard-to-debug control flow.
