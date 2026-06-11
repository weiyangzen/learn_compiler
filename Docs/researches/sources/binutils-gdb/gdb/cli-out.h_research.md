# Research: sources/binutils-gdb/gdb/cli-out.h

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli-out.h`
- Purpose: declaration of `cli_ui_out`, GDB’s CLI-specific `ui_out` implementation.
- Important symbols/config: `m_streams` stream stack, `m_suppress_output`, nested `cli_progress_info` (`pos`, `state`, `last_update`), overrides for all major `ui_out` hooks, `clear_progress_notify`, `cli_display_match_list`.
- Dependencies: inherits from `ui_out`; uses `ui_file`, `ui_file_style`, `progress_update::state`, `LONGEST`/`ULONGEST`, and `std::chrono`/`std::vector`.
- Integration role: defines the contract used by `cli-interp.c` and any CLI-oriented code that needs a `ui_out` instance with table/field/progress semantics.
- Risks/study notes: state is mutable and stack-based, so call ordering matters (`do_progress_start`/`notify`/`end`, `do_redirect` push/pop); `suppress_output()` is protected and minimal, reflecting that suppression is an implementation detail of table emission, not a general filtering API.
