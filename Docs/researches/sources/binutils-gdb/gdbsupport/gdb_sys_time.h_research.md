# Research: sources/binutils-gdb/gdbsupport/gdb_sys_time.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_sys_time.h`
Includes `<sys/time.h>` and on MinGW-w64 undefines gnulib’s replacement `timeval`/`gettimeofday` to avoid ABI conflicts with native libraries like Winsock. This is subtle portability glue; study it when mixing gnulib and native Windows APIs.
