# Research: sources/binutils-gdb/readline/readline/histfile.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/histfile.c`
Purpose: reads, writes, appends, and truncates persistent history files, including timestamped and multiline-entry formats. Important symbols/configuration: `history_file_version`, `history_write_timestamps`, `history_multiline_entries`, `history_lines_read_from_file`, `history_lines_written_to_file`, plus helpers for default filename selection, temp files, symlink-aware rename/restore, and optional `mmap` I/O.

Dependencies/integration: builds on `history.h` entry APIs (`add_history`, `add_history_time`) and the private `_hs_append_history_line` from `history.c`; also depends on `posixstat.h`, OS `open/read/write/rename/chown`, `sh_get_env_value`, and platform feature macros like `HISTORY_USE_MMAP` and `_WIN32`. Risks/study notes: file handling is portability-heavy and security-sensitive; `history_truncate_file()` assigns `history_lines_written_to_file = orig_lines - lines` on the shared exit path even though `orig_lines` is only initialized later, and multiline/timestamp mode is inferred heuristically from file contents and global comment-char state.
