# Research: sources/binutils-gdb/gnulib/import/m4/sys_stat_h.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sys_stat_h.m4`
Provides the configure-time side of a GNU-like `<sys/stat.h>`. It checks stat macro quality, ensures `mode_t`, optionally enables Windows timestamp and 64-bit `st_size` handling, defines `nlink_t` when missing, and seeds a large matrix of `HAVE_*`/`REPLACE_*` values for stat-family APIs. Integration touches large-file and Windows-specific macros; study focus should be on how header replacement and per-function replacement flags are separated.
