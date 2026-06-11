# Research: sources/binutils-gdb/gdb/reverse.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/reverse.c`
- Purpose: implements user-facing reverse execution commands and bookmark management for execution history.
- Important symbols: `exec_reverse_once` temporarily switches `execution_direction` to `EXEC_REVERSE` via `make_scoped_restore`, then reuses normal commands (`step`, `next`, `continue`, etc.); command wrappers are `reverse_step`, `reverse_next`, `reverse_stepi`, `reverse_nexti`, `reverse_continue`, `reverse_finish`. Bookmark state lives in `struct bookmark`, `all_bookmarks`, and `bookmark_count`.
- Dependencies/configuration: uses target capability checks (`target_can_execute_reverse`, `target_get_bookmark`, `target_goto_bookmark`), CLI registration helpers (`add_com`, `add_info`, `add_cmd`, aliases), register/frame helpers (`get_thread_regcache`, `regcache_read_pc`, `find_sal_for_pc`, `get_current_frame`), and parser helpers like `number_or_range_parser`.
- Integration role: bridges core infrun reverse-execution support into CLI commands; bookmark commands provide a target-backed opaque history marker plus local metadata (`pc`, `sal`, display number).
- Risks/study notes: bookmark persistence is entirely session-local except for target-supplied opaque IDs; quoted/special bookmark arguments bypass numeric lookup and are handed directly to the target; bookmark display prints `opaque_data` as a string, so the target-supplied bookmark identifier must be string-compatible for sane output.
