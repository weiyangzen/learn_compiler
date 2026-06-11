# Research: sources/binutils-gdb/gnulib/import/m4/fstatat.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/fstatat.m4`
Purpose: validates `fstatat`, especially AIX 7.1 zero-flag behavior and lstat-on-slashed-symlink semantics. Important outputs are `HAVE_FSTATAT`, `REPLACE_FSTATAT`, and possibly `HAVE_WORKING_FSTATAT_ZERO_FLAG`; dependencies include system extensions, `gl_FUNC_LSTAT_FOLLOWS_SLASHED_SYMLINK`, host detection, and a runtime probe using `AT_FDCWD`. Integration role: selects `lib/fstatat.c` when libc behavior is incomplete or Solaris-specific quirks apply. Risks/study notes: cross guesses are explicit for AIX; replacement can be forced even if zero-flag works, due to symlink semantics or Solaris behavior.
