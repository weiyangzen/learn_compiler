# Research: sources/binutils-gdb/gnulib/import/m4/clock_time.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/clock_time.m4`
Checks for `clock_getres`, `clock_gettime`, and `clock_settime`, and discovers any required link library (`-lrt` or `-lposix4`). The main macro is `gl_CLOCK_TIME`, which sets `LIB_CLOCK_GETTIME` and `HAVE_*` function results without globally polluting `LIBS`. It integrates into build/link decisions for time-related modules. Risk is low and mostly about old Solaris library naming.
