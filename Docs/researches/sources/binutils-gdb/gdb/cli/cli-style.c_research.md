# Research: sources/binutils-gdb/gdb/cli/cli-style.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-style.c`
- Purpose: implements CLI styling state, style-specific `set/show` subcommands, terminal/environment gating, and emoji-prefixed warning/error decoration.
- Important symbols: global toggles `cli_styling`, `source_styling`, `disassembler_styling`, `emoji_styling`; `cli_style_option` methods convert stored foreground/background/intensity into `ui_file_style` and register `set/show` trees; `disable_styling_from_environment`, `term_cli_styling`, `emojis_ok`, `print_warning_prefix`, and `print_error_prefix` provide runtime policy.
- Dependencies: built atop `cli-setshow` registration helpers, command registration APIs, `observable` notifications, `source-cache`, and charset detection (`host_charset`).
- Integration role: this file defines the user-facing `set style ...` command hierarchy and the globally shared style objects (`file_name_style`, `command_style`, etc.) that other subsystems use when printing styled text.
- Risks: environment suppression and explicit user toggles interact; once `disable_cli_styling()` is called, callers must not assume styles are active. Emoji behavior is heuristic in `AUTO_BOOLEAN_AUTO` mode and tied to UTF-8 host charset, not terminal feature probing beyond that.
- Study notes: `cli_style_option::changed` gives per-style observability; disassembler “address” and “symbol” are aliases to the general address/function styles, so changes share state rather than copy it.
