# Research: sources/binutils-gdb/gdb/cli-out.c

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli-out.c`
- Purpose: concrete `ui_out` backend for the classic GDB CLI. It renders tables, fields, free text, styled messages, readline completion lists, and terminal progress bars onto a stack of `ui_file` streams.
- Important symbols/config: `cli_ui_out::{do_table_*, do_field_*, do_message, do_redirect, do_progress_*}`, `progress_bars_enabled`, `MIN_CHARS_PER_LINE`, `MAX_CHARS_PER_LINE`, `show_progress_bars_enabled`, `cli_display_match_list`.
- Dependencies: `ui-out` virtual interface, `ui_file` styling/wrapping APIs, `current_ui` interactivity checks, `get_chars_per_line`, `buffered-streams` for `get_unbuffered`, GNU readline hooks (`rl_*`), and command registration via `add_setshow_*`.
- Integration role: this is the CLI presentation layer used by the CLI interpreter; it translates structured output from core GDB subsystems into plain terminal output while preserving optional styling and progress behavior.
- Risks/study notes: output suppression is table-specific and assumes non-recursive table use; `do_redirect(nullptr)` blindly pops `m_streams`; alignment uses `strlen`, so display width is byte-count based rather than terminal cell aware; progress code assumes `m_progress_info.back()` exists after `do_progress_start`; progress bars are intentionally disabled on narrow/non-interactive terminals.
