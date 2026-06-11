# Research: sources/binutils-gdb/gnulib/import/m4/closedir.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/closedir.m4`
Configures `closedir` availability and whether it must be wrapped for `fchdir` bookkeeping or OS/2 `dirfd` support. Main macro `gl_FUNC_CLOSEDIR` sets `HAVE_CLOSEDIR` and possibly `REPLACE_CLOSEDIR`. It integrates with the directory-descriptor portability stack. Risk is low but replacement decisions are coupled to other modules, so reading it in isolation can be misleading.
