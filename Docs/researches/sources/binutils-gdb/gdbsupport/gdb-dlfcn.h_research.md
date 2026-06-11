# Research: sources/binutils-gdb/gdbsupport/gdb-dlfcn.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb-dlfcn.h`
Declares `gdb_dlhandle_up`, `gdb_dlopen`, `gdb_dlsym`, and `is_dl_available`. This is a thin RAII/API boundary around dynamic loading; study it with the `.cc` file for the exact failure behavior.
