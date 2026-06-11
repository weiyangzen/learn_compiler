# Research: sources/binutils-gdb/gnulib/import/chown.c

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/chown.c`
Purpose: replacement `rpl_chown` that normalizes multiple libc/kernel bugs: `-1` owner/group handling, symlink behavior, trailing slash issues, and ctime-update bugs. Key configuration macros are `HAVE_CHOWN`, `CHOWN_FAILS_TO_HONOR_ID_OF_NEGATIVE_ONE`, `CHOWN_MODIFIES_SYMLINK`, `CHOWN_TRAILING_SLASH_BUG`, and `CHOWN_CHANGE_TIME_BUG`. Integration role is to provide POSIX-closer ownership changes via stat/open/fchown/chmod fallbacks. Risk: semantics vary a lot by platform bug profile, and the symlink workaround can fail on unreadable/unwritable targets.
