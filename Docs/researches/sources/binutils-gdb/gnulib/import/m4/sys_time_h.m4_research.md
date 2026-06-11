# Research: sources/binutils-gdb/gnulib/import/m4/sys_time_h.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sys_time_h.m4`
Configures gnulib’s `<sys/time.h>` wrapper. It checks native header presence, probes `struct timeval` existence and whether `tv_sec` is wide enough relative to `time_t`, then exports `HAVE_SYS_TIME_H`, `HAVE_STRUCT_TIMEVAL`, `REPLACE_GETTIMEOFDAY`, and `REPLACE_STRUCT_TIMEVAL`. The interesting portability risk is Windows, where `timeval` may only come from `<winsock2.h>` and may be too narrow even when present.
