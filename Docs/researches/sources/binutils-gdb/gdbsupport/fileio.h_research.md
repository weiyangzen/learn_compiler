# Research: sources/binutils-gdb/gdbsupport/fileio.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/fileio.h`
Defines the File-I/O protocol constants and wire structs (`fio_stat`, `fio_timeval`) plus conversion APIs. Important symbols are `fileio_open_flag`, `fileio_mode_flag`, `fileio_error`, `host_to_bigendian`, and `host_to_fileio_stat`; study it as a schema/header for protocol compatibility, not just a utility header.
