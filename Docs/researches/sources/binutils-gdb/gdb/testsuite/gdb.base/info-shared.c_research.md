# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/info-shared.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/info-shared.c`
Uses `dlopen`, `dlsym`, and `dlclose` on `SHLIB1_NAME`/`SHLIB2_NAME`, with `stop()` markers between phases. Integration role is explicit runtime DSO load/unload transitions for `info sharedlibrary` tests; risk is dependency on correct compile-time library-name macros and successful dynamic linking.
