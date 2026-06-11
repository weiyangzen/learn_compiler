# Research: sources/binutils-gdb/gdbsupport/gdb_unlinker.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_unlinker.h`
RAII helper `gdb::unlinker` that unlinks a stored filename on scope exit unless `keep()` is called. Study note: it stores a raw `const char *` view, not an owned string, so the filename storage must outlive the unlinker.
