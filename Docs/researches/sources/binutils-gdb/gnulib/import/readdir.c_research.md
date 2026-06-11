# Research: sources/binutils-gdb/gnulib/import/readdir.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/readdir.c`
Purpose: Windows `readdir` emulation over `FindNextFileA`, mapping Win32 attributes into `dirent.d_type` and reusing internal storage for the returned `struct dirent *`. Important symbols are `dirp->status`, `dirp->current`, and file-type mapping to `DT_DIR`/`DT_LNK`/`DT_REG`/`DT_UNKNOWN`; dependency is `"dirent-private.h"`. Integration role: sequential directory iteration for the Windows `DIR` implementation; risk/study note: returned entries alias internal `DIR` memory, as on POSIX, and dot entries are intentionally not synthesized.
