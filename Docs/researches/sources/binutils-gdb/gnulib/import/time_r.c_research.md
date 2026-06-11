# Research: sources/binutils-gdb/gnulib/import/time_r.c

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/time_r.c`
- Purpose: fallback implementations of `gmtime_r` and `localtime_r`.
- Important symbols/configuration: helper `copy_tm_result` copies the result of non-reentrant `gmtime`/`localtime` into caller storage.
- Dependencies/integration: depends only on `<time.h>` and the availability of plain `gmtime`/`localtime`.
- Risks/study notes: thread-safety is only partial; if underlying `gmtime`/`localtime` use shared static storage, the copy avoids exposing that storage but does not make concurrent calls race-free inside the C library.
