# Research: sources/binutils-gdb/libiberty/fnmatch.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/fnmatch.c`
- Purpose: fallback/glibc-derived glob matcher implementing `?`, `*`, bracket classes, escapes, and several POSIX/GNU flags.
- Important symbols/configuration: single `fnmatch` implementation guarded out on GNU libc builds; respects `FNM_CASEFOLD`, `FNM_FILE_NAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, and `FNM_LEADING_DIR`.
- Dependencies/integration: uses `<fnmatch.h>` and `safe-ctype.h`; recursive call occurs in `*` handling.
- Risks/study notes: recursion on `*` can be expensive on adversarial patterns. Character-class handling is old and byte-oriented, not locale/Unicode aware.
