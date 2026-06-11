# Research: sources/binutils-gdb/gdbsupport/gdb_proc_service.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_proc_service.h`
Compatibility header for `proc_service.h`/`libthread_db` integration, including fallback typedefs/APIs when the system lacks native headers and `PS_EXPORT` visibility forcing. This is highly ABI-sensitive: types like `lwpid_t`, `prgregset_t`, and callback signatures must match external thread-debug libraries exactly.
