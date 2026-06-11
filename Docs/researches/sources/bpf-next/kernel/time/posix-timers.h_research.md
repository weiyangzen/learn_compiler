# Research: sources/bpf-next/kernel/time/posix-timers.h

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/posix-timers.h`
- Purpose: internal header defining the POSIX timer backend interface used by `posix-timers.c` and clock-specific implementations.
- Important symbols/config: `TIMER_RETRY`, `enum posix_timer_state`, and `struct k_clock` function table (`clock_get*`, `clock_set`, `clock_adj`, `timer_*`, `nsleep`).
- Dependencies: assumes `struct k_itimer`, `timespec64`, `itimerspec64`, and `__kernel_timex` from surrounding kernel headers.
- Integration role: standardizes how realtime/monotonic/CPU/dynamic/alarm clocks plug into the generic POSIX timer core.
- Risks: missing or inconsistent backend methods change syscall support surface (`NULL` means `-EINVAL`/`-EOPNOTSUPP` in callers). Semantics of `timer_arm`, `timer_try_to_cancel`, and `timer_wait_running` are especially concurrency-sensitive.
- Study notes: this is the contract to keep in mind while reading both `posix-timers.c` and `posix-cpu-timers.c`.
