# Research: sources/bpf-next/include/linux/sched/debug.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/debug.h`
Purpose: scheduler/task debugging and inspection API. It exposes task dumps, state dumps, register/stack printers, and proc-scheduler report entry points.
Key symbols: `dump_cpu_task()`, `show_state_filter()`, `show_regs()`, `show_stack()`, `sched_show_task()`, `proc_sched_show_task()`, `proc_sched_set_task()`, and `__sched` section markers.
Integration / risks / study notes: `__sched` and `__sched_text_{start,end}` are linker/annotation plumbing used for wchan filtering and scheduler text grouping. Output formats are debug-oriented and not stable ABI.
