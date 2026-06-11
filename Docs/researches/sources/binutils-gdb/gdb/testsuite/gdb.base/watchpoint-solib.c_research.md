# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib.c`
Loader executable for the shared-library watchpoint test. `open_shlib()` uses `dlopen`/`dlsym` (or Win32 equivalents via macros) to resolve `foo`, invoke it twice, then `dlclose`; `SHLIB_NAME` must be provided by the harness. Risks are platform-specific dynamic loader APIs and error-text differences.
