# Research: sources/binutils-gdb/gdb/top.h

Source group: `group-000395-5fa99238f0d1`
Grouped report: `Docs/researches/groups/group-000395-5fa99238f0d1_research.md`

## `sources/binutils-gdb/gdb/top.h`
- Purpose: public interface for `top.c`, exporting startup, command execution, prompt management, history/init, quit, sync-wait, and command-input utilities.
- Important symbols: `confirm`, `inhibit_gdbinit`, `interactive_mode`; `execute_command`, `execute_command_to_string`, `prepare_execute_command`, `maybe_wait_sync_command_done`, `gdb_init`, `read_command_file`, `check_quiet_mode`, and `unbuffer_stream`.
- Dependencies: includes event-loop support, iterator helpers, and `value.h`; declares shared globals used by `event-top.c` (`source_line_number`, `source_file_name`, `history_expansion_p`, `server_command`, `lim_at_start`).
- Integration role: defines the contract between the top-level command loop and other subsystems, especially event-top, CLI/MI command runners, and initialization code.
- Risks/study notes: the header exposes several mutable globals rather than encapsulated APIs, reflecting legacy cross-module coupling; comments note some variables should become `static` again after event-loop consolidation, so this interface preserves historical leakage.
