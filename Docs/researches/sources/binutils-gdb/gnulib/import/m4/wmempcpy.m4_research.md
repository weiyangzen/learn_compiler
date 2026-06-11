# Research: sources/binutils-gdb/gnulib/import/m4/wmempcpy.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/wmempcpy.m4`
Checks for `wmempcpy` in a way compatible with gnulib’s `<wchar.h>` wrapper. It forces system extensions and `restrict`, then uses `AC_CHECK_FUNCS_ONCE` to set `HAVE_WMEMPCPY`. Integration is straightforward; the main point is that declaration shape in the generated header depends on both extensions and C qualifier support.
