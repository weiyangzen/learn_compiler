# Research: sources/binutils-gdb/gnulib/import/rewinddir.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/rewinddir.c`
Purpose: Windows `rewinddir` emulation that closes the current search handle and restarts `FindFirstFileA` with the stored mask. Important state is `dirp->current`, `dirp->status`, and `dirp->dir_name_mask` from `"dirent-private.h"`. Integration role: supports repeated scans over emulated `DIR*`; study note: errors are deferred by storing `ENOENT`/end markers for the next `readdir()` call.
