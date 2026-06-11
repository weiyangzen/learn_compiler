# Research: sources/binutils-gdb/gnulib/import/stat-time.h

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/stat-time.h`
Purpose: normalize access to `struct stat` timestamps and nanoseconds across many incompatible layouts, and optionally normalize Solaris 11 negative-`tv_nsec` bugs. Important symbols/macros: `STAT_TIMESPEC`, `STAT_TIMESPEC_NS`, getters like `get_stat_mtime`, `get_stat_birthtime`, and `stat_time_normalize`; dependencies are `<sys/stat.h>`, `<time.h>`, `"intprops.h"`. Integration role: ABI-facing timestamp accessor layer; risks/study notes: birth-time support is opportunistic and sometimes guessed around buggy OS behavior.
