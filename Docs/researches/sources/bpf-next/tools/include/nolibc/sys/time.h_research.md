# Research: sources/bpf-next/tools/include/nolibc/sys/time.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/time.h`
- Purpose: implements `gettimeofday()` via `clock_gettime(CLOCK_REALTIME)` rather than a direct syscall.
- Important symbols: forward declaration `static int _sys_clock_gettime(...)`, `_sys_gettimeofday`, `gettimeofday`.
- Dependencies: `../arch.h`, `../sys.h`; depends on `_sys_clock_gettime` being provided elsewhere in the nolibc time layer.
- Integration role: bridges the older `timeval` API onto the newer clock API while keeping nolibc small.
- Risks/study notes: `tz` is explicitly ignored except for a comment noting non-NULL is undefined behavior. This header has cross-header coupling: it needs `_sys_clock_gettime` from another header.
