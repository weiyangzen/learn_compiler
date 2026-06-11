# Research: sources/binutils-gdb/gnulib/import/mbtowc-lock.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/mbtowc-lock.c`
Implements the shared internal lock accessor used by `mbrtowc`/`mbrtoc32` when libc `mbtowc` is not thread-safe. Depending on platform it exports `gl_get_mbtowc_lock` returning a Windows `CRITICAL_SECTION *`, `pthread_mutex_t *`, or C11 `mtx_t *`; it also handles DLL export mechanics and a MinGW/Cygwin import-pointer compatibility hack. This file is ABI-relevant because the lock accessor symbol may cross shared-library boundaries.
