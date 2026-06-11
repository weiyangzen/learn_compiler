# Research: sources/binutils-gdb/readline/readline/examples/histexamp.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/histexamp.c`
Purpose: interactive example for the history library without using `readline()`.

Important symbols/configuration:
- Loop reads with `fgets`, then calls `history_expand`.
- Commands:
  - `save` -> `write_history("history_file")`
  - `read` -> `read_history("history_file")`
  - `list` -> `history_list()` + `history_get_time()`
  - `delete N` -> `remove_history(which)`
- Uses `using_history()` before list/navigation operations.

Dependencies:
- `libhistory` only; no Readline editing API.
- Time formatting uses `strftime` and `localtime`.

Integration role:
- Demonstrates history expansion and persistence independent of interactive line editing.

Risks:
- `strncpy(line, expansion, sizeof(line) - 1)` does not explicitly append a terminating NUL.
- `remove_history(which)` appears to use the user-supplied number directly, while list display prints `i + history_base`; this may misalign numbering depending on `history_base`.
- Deletion path frees `entry->line` and `entry`, but not `entry->data` if present.

Study notes:
- Useful for understanding where `libhistory` stops and `libreadline` begins.
- `history_expand` result handling is the main API behavior to study here.
