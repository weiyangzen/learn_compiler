# Research: sources/binutils-gdb/gnulib/import/m4/dup2.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/dup2.m4`
Performs a detailed runtime check of `dup2`, covering `dup2(fd, fd)`, `FD_CLOEXEC` preservation, bad-fd errno, Android `dup3`-style behavior, and directory-fd support. Important macros are `gl_FUNC_DUP2` and `gl_PREREQ_DUP2`, which may set `REPLACE_DUP2` and request `setdtablesize`. It integrates into gnulib’s fd portability and bookkeeping layers. Risk is high relative to typical probes because many subtle semantics are encoded here and cross guesses are host-specific.
