# Research: sources/binutils-gdb/gnulib/import/lstat.c

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/lstat.c`
Implements `rpl_lstat` to normalize lstat behavior for trailing slashes on symlinks, especially older Solaris semantics. Important pieces are the `orig_lstat` helper, `stat_time_normalize`, checks of `S_ISDIR`/`S_ISLNK`, and the preprocessor trick `__need_system_sys_stat_h` to avoid recursive replacement headers. It depends on both system and gnulib `sys/stat.h` views, `stat-time.h`, `errno.h`, and `string.h`. Risk is pathname-edge handling: this wrapper intentionally changes behavior only in the trailing-slash/symlink case, so correctness depends on matching POSIX expectations exactly.
