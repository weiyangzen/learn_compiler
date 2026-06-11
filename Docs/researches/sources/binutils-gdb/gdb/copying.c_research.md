# Research: sources/binutils-gdb/gdb/copying.c

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/copying.c`
- Generated runtime implementation of the `copying` and `warranty` CLI commands, printing GPLv3 text through `gdb_printf`.
- Important symbols: `show_copying_command`, `show_warranty_command`, and `INIT_GDB_FILE(copying)` registering both normal and `info` aliases.
- Integration role: user-facing legal/help text in GDB. Study note: file is marked generated/read-only; edits belong in `copying.awk`, not here.
