# Research: sources/binutils-gdb/libiberty/unlink-if-ordinary.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/unlink-if-ordinary.c`
- Purpose: deletes a path only if it refers to a regular file or symlink.
- Important symbols/config: uses `lstat` plus `S_ISREG`/`S_ISLNK`; if `S_ISLNK` is unavailable it aliases `lstat` to `stat`.
- Dependencies/integration/risks/study notes: depends on `<sys/stat.h>`, `<unistd.h>`, and `libiberty.h`; this is a safety wrapper for cleanup paths. The implementation returns `1` both for “special file” and for `lstat` failure, which does not match the comment’s promised negative-on-error behavior.
