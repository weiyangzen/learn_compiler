# Research: sources/binutils-gdb/gnulib/import/fstatat.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fstatat.c`
Purpose: replacement/workaround for `fstatat`, mainly Solaris 9 slash/symlink behavior and platforms lacking a good native implementation. It either wraps native `fstatat` with fixes or instantiates a generic at-function emulation.

Important symbols: `rpl_fstatat`, `normal_fstatat`, `AT_SYMLINK_NOFOLLOW`, `LSTAT_FOLLOWS_SLASHED_SYMLINK`, `AT_FUNC_*` macro block. The native-fix path also mentions AIX `AT_FDCWD, ..., 0` bugs.

Dependencies: `stat-time.h`, `<fcntl.h>`, `<sys/stat.h>`, optionally `at-func.c`. Integration role is part of gnulib’s fd-relative filesystem API family.

Risks/study notes: semantics around trailing `/` and symlink following are intentionally corrected, so behavior may differ from broken libc calls. The fallback path depends on generated macro-based inclusion of `at-func.c`, which is easy to overlook in static analysis.
