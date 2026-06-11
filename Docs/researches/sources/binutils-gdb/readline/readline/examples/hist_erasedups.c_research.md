# Research: sources/binutils-gdb/readline/readline/examples/hist_erasedups.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/hist_erasedups.c`
Purpose: utility that loads a history file, removes duplicate entries, and writes it back.

Important symbols/configuration:
- CLI supports `-t` to enable `history_write_timestamps`.
- Core routine `hist_erasedups()` walks backward with `previous_history()` and removes earlier duplicates via `remove_history`.
- Duplicate test uses `STREQ`.

Dependencies:
- History library APIs: `read_history`, `write_history`, `using_history`, `previous_history`, `where_history`, `history_get`, `remove_history`, `history_base`, `history_offset`.
- POSIX `getopt`, environment variable `HISTFILE`.

Integration role:
- Example of non-interactive history-file maintenance using `libhistory` directly.

Risks:
- Removed `HIST_ENTRY *` objects are not freed after `remove_history`, so this tool likely leaks memory during execution.
- Return value `r` from `hist_erasedups()` is the final cursor/index state, not a count of removed entries.
- Time-stamp behavior depends entirely on the global `history_write_timestamps`.

Study notes:
- The backward outer traversal is important: it preserves the most recent duplicate and deletes older instances.
- `history_offset--` is manually adjusted after each removal to keep traversal stable.
