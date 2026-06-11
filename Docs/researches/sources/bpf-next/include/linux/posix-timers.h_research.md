# Research: sources/bpf-next/include/linux/posix-timers.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/posix-timers.h`
Declares POSIX timer and CPU-timer internals, including clockid encoding helpers, CPU timer queue wrappers, `struct k_itimer`, and lifecycle/signal-delivery helpers. It depends on alarmtimer, pid/signal/task internals, hrtimer/timerqueue, rcuref, and `CONFIG_POSIX_TIMERS*`; the `k_itimer` layout separates read-mostly and hot fields and embeds different timer backends in a union. Integration-wise this is core kernel timer infrastructure connecting syscalls, signal queues, per-task/per-process CPU timers, and alarm timers; study risks are clockid encoding assumptions, refcounting via `rcuref`, and the many config-dependent no-op/stub paths.
