# Research: sources/bpf-next/include/linux/time.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/time.h`
- Purpose: common kernel time helpers bridging user copy, `timespec64`, legacy time32, and calendar conversion.
- Important symbols: `sys_tz`, `get_/put_timespec64`, `get_/put_itimerspec64`, `mktime64`, `do_utimes`, `struct tm`, `time64_to_tm`, `itimerspec64_valid()`, 32-bit relative-time macros `time_after32`, `time_before32`, `time_between32`.
- Dependencies: cache/math helpers, `time64.h`, legacy `time32.h`, vdso time helpers, POSIX timers config.
- Integration role: shared conversion/validation layer for syscalls, filesystem timestamp setting, and clock/calendar math.
- Risks/study notes: this header still carries legacy `struct timezone` and time32 compatibility interfaces; the 32-bit comparison macros are only safe for relative times within the documented wrap window.
