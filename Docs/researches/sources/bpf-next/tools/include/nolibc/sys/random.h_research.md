# Research: sources/bpf-next/tools/include/nolibc/sys/random.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/random.h`
- Purpose: NOLIBC wrapper for `getrandom(2)`.
- Important symbols: `_sys_getrandom`, `getrandom`.
- Dependencies: `../arch.h`, `../sys.h`, `<linux/random.h>`.
- Integration role: minimal entropy/sys-random access for tools built without libc.
- Risks/study notes: header is thin by design; buffering, retry-on-`EINTR`, and flag policy are left to callers.
