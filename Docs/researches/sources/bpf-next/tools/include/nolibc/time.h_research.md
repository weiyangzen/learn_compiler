# Research: sources/bpf-next/tools/include/nolibc/time.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/time.h`
- Purpose: core nolibc time API layer covering clocks, nanosleep, `time()`, and POSIX timers.
- Important symbols: compile-time time64 guards, `_sys_clock_getres/gettime/settime/nanosleep`, `clock_*`, `difftime`, `nanosleep`, `time`, `_sys_timer_*`, `timer_*`.
- Dependencies: `std.h`, `arch.h`, `types.h`, `sys.h`, `<linux/signal.h>`, `<linux/time.h>`, plus `_sys_gettimeofday` from the sys/time layer.
- Integration role: central time ABI adapter for the nolibc subset, with per-syscall time32/time64 selection.
- Risks/study notes: `clock_nanosleep()` intentionally returns a positive error number by negating the raw syscall result, unlike most wrappers that use `__sysret`; callers must know this semantic difference. `time()` assumes `_sys_gettimeofday()` “cannot fail” and does not inspect a return code.
