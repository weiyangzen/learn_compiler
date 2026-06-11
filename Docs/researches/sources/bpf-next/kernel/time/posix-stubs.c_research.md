# Research: sources/bpf-next/kernel/time/posix-stubs.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/posix-stubs.c`
- Purpose: provides minimal POSIX clock syscall stubs when `CONFIG_POSIX_TIMERS=n`.
- Important symbols/config: syscall implementations for `clock_settime`, `clock_gettime`, `clock_getres`, `clock_nanosleep`, plus 32-bit compat variants under `CONFIG_COMPAT_32BIT_TIME`. Only `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, and `CLOCK_BOOTTIME` are accepted.
- Dependencies: timekeeping APIs (`ktime_get_*`, `do_sys_settimeofday64`, `hrtimer_nanosleep`), time namespaces (`timens_add_*`, `timens_ktime_to_host`), userspace marshaling helpers (`get_timespec64`, `put_timespec64`, old-timespec helpers).
- Integration role: preserves basic userspace ABI for common clocks even without full POSIX timer infrastructure; notably does not expose timer_create/set/delete or CPU clocks.
- Risks: behavior is intentionally incomplete; callers expecting richer POSIX clock/timer support get `-EINVAL`. Namespace handling exists only where explicitly coded.
- Study notes: useful contrast file for understanding which semantics belong to full POSIX timers versus generic hrtimer-based sleep/gettime support.
