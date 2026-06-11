# Research: sources/binutils-gdb/gnulib/import/fstat.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fstat.c`
Purpose: replacement `fstat` that normalizes timestamps and works around platform bugs. It also handles gnulib directory pseudo-fds and Windows timezone-dependent timestamp issues.

Important symbols: `rpl_fstat`, `orig_fstat`, `stat_time_normalize`, `_gl_directory_name`, `_gl_fstat_by_handle`. Windows code converts via OS handle instead of trusting CRT `fstat`.

Dependencies: `<sys/stat.h>`, `stat-time.h`, Windows `stat-w32.h` / `_get_osfhandle` when native Windows. Integration role is a base stat primitive used by higher-level path and directory code.

Risks/study notes: behavior can diverge from raw libc `fstat`, especially for synthetic directory descriptors and normalized timestamp fields. The `__need_system_sys_stat_h` include trick prevents accidental self-recursion through macro replacements.
