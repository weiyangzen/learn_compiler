# Research: sources/bpf-next/tools/include/nolibc/sys/resource.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/resource.h`
- Purpose: implements `getrlimit`/`setrlimit` on top of `prlimit64(2)`.
- Important symbols: `_sys_prlimit64`, `getrlimit`, `setrlimit`.
- Dependencies: `../sys.h`; `<linux/resource.h>` for `struct rlimit`, `struct rlimit64`, resource IDs.
- Integration role: normalizes resource-limit access around the modern syscall even if legacy syscalls differ by arch.
- Risks/study notes: `getrlimit()` copies fields into caller memory even after `_sys_prlimit64` failure; callers rely on return code to ignore potentially stale output.
