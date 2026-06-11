# Research: sources/binutils-gdb/gnulib/import/m4/wmemchr.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/wmemchr.m4`
Configures `wmemchr` availability without relying on `AC_CHECK_FUNCS`, specifically to handle MSVC inline definitions. `gl_FUNC_WMEMCHR` link-tests a call expression and clears `HAVE_WMEMCHR` if unavailable. The study note is that gnulib often prefers link tests over symbol checks when headers may provide only inline implementations.
