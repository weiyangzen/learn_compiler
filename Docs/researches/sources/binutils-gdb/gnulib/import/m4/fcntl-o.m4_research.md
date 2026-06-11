# Research: sources/binutils-gdb/gnulib/import/m4/fcntl-o.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/fcntl-o.m4`
Purpose: validates whether `O_NOATIME` and `O_NOFOLLOW` are not just declared but actually work. Important outputs are `HAVE_WORKING_O_NOATIME` and `HAVE_WORKING_O_NOFOLLOW`; dependencies include `AC_USE_SYSTEM_EXTENSIONS`, `AC_CANONICAL_HOST`, `unistd.h`, `symlink`, and runtime `open/stat/read` tests. Integration role: feeds `fcntl.h` replacement/header logic so gnulib can mask broken flags. Risks/study notes: strong dependence on `AC_RUN_IFELSE`; cross-compiles collapse to `0` for these flags except on a few explicitly guessed hosts.
