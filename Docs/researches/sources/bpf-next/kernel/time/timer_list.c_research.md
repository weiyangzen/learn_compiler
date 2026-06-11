# Research: sources/bpf-next/kernel/time/timer_list.c

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/timer_list.c`
- Purpose: diagnostic dumping of active hrtimers and tick devices via `/proc/timer_list` and SysRq-Q.
- Important symbols: `struct timer_list_iter`, `SEQ_printf()`, `print_timer()`, `print_active_timers()`, `print_cpu()`, `print_tickdevice()`, `sysrq_timer_list_show()`, procfs seq operations.
- Configuration gates: `CONFIG_PROC_FS` for `/proc/timer_list`; `CONFIG_GENERIC_CLOCKEVENTS` and `CONFIG_TICK_ONESHOT` expand dump content.
- Dependencies: hrtimer per-CPU bases, tick device APIs, procfs/seq_file, kallsyms for `%ps`, watchdog touch helpers.
- Integration role: read-only observability tool for timer and clockevent state; useful when studying live kernel timing behavior rather than implementing it.
- Risks: deliberately uses unlock/relock while iterating active timers, so output is best-effort and may be stale; O(N^2) traversal is explicitly accepted for diagnostics.
- Study notes: this file reports hrtimers and tick devices, not the low-resolution timer wheel buckets from `timer.c`; that distinction matters when correlating runtime dumps with timer subsystems.
