# Research: sources/binutils-gdb/gnulib/import/getcwd.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/getcwd.c`
Purpose: full portable `getcwd` implementation that can reconstruct the absolute path by walking up parent directories. It supports both efficient `openat`-based traversal and a fallback using repeated `..` paths.

Important symbols: `__getcwd_generic`, `HAVE_OPENAT_SUPPORT`, `MATCHING_INO`, `BIG_FILE_NAME_LENGTH`, `DEEP_NESTING`. It compares `(st_dev, st_ino)` against parent directory entries to rebuild the path from the bottom up.

Dependencies: `dirent`, `stat`, `openat`, `fdopendir`, `pathmax.h`, optional `msvc-inval.h`. Integration role is the robust portability implementation used when system `getcwd` is missing or unreliable.

Risks/study notes: algorithmic complexity and correctness hinge on filesystem metadata, readable parent dirs, and sane `readdir`/`stat` behavior. The code deliberately falls back from matching `d_ino` to full `lstat` checks because some environments lie about inode values.
