# Research: sources/binutils-gdb/gnulib/import/getdelim.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/getdelim.c`
Purpose: replacement `getdelim` that grows a caller-owned buffer while reading from `FILE*` up to a delimiter. It supports locked or unlocked stdio depending on configuration.

Important symbols: `getdelim`, `alloc_failed`, `getc_maybe_unlocked`, `SSIZE_MAX`, `USE_UNLOCKED_IO`. Buffer growth is generous (`2 * n + 1`) and guarded against signed-size overflow.

Dependencies: `<stdio.h>`, `<stdlib.h>`, `<errno.h>`, optional `unlocked-io.h`. Integration role is standard GNU/POSIX line-oriented input support, also backing `getline`.

Risks/study notes: returns `-1` both on EOF-before-data and on error, matching standard semantics. The file explicitly disables nonnull attributes because GCC would otherwise optimize away argument validation.
