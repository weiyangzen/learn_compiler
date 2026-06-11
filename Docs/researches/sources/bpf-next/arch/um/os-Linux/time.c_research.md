# Research: sources/bpf-next/arch/um/os-Linux/time.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/time.c`
Purpose: host timer implementation, monotonic/realtime clock reads, and idle sleep integration. Important symbols: `os_timer_create()`, `os_timer_set_interval()`, `os_timer_one_shot()`, `os_timer_disable()`, `os_nsecs()`, `os_idle_prepare()`, `os_idle_sleep()`. Dependencies: POSIX timers with `SIGEV_THREAD_ID`, `signalfd`, `IPI_SIGNAL`, `timer_alarm_pending()`, and UML scheduler checks. Integration role: supplies the host wall-clock/timer source used by `kernel/time.c` when not in pure simulated modes and provides a safe idle wait primitive. Risks/study notes: `os_idle_sleep()` must handle both timer and IPI wakeups without losing RT signal payloads, hence the `signalfd` design instead of plain `sigsuspend`.
