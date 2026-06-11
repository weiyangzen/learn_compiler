# Research: sources/bpf-next/tools/include/nolibc/sys/timerfd.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/timerfd.h`
- Purpose: NOLIBC wrappers for `timerfd_create`, `timerfd_gettime`, and `timerfd_settime`.
- Important symbols: `_sys_timerfd_create/gettime/settime`, public `timerfd_*`.
- Dependencies: `../sys.h`, `../time.h`, `<linux/timerfd.h>`; uses `__nolibc_assert_time64_type` and `__nolibc_assert_native_time64`.
- Integration role: exposes timerfd functionality with compile-time selection of time32 vs time64 syscalls.
- Risks/study notes: time ABI compatibility is enforced by static assertions, so mismatched struct layouts fail at compile time rather than degrade silently.
