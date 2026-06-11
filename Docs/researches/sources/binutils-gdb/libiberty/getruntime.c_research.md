# Research: sources/binutils-gdb/libiberty/getruntime.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/getruntime.c`
- Purpose: returns process runtime in microseconds, preferring CPU time over wall-clock time.
- Important symbols/configuration: `get_run_time` selects `getrusage`, then `times`, then `clock`; `GNU_HZ` is derived from `_SC_CLK_TCK`, `HZ`, or `CLOCKS_PER_SEC`.
- Dependencies/integration: conditional inclusion of `<sys/resource.h>`, `<sys/times.h>`, and `<time.h>` based on host capabilities.
- Risks/study notes: precision and semantics vary by backend. The `clock()` fallback can underrepresent or approximate elapsed execution time depending on libc/platform behavior.
