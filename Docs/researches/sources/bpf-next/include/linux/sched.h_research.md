# Research: sources/bpf-next/include/linux/sched.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched.h`
Purpose: central scheduler/task header defining task state bits, core scheduler APIs, scheduling entities, and the full `struct task_struct`. It is the top-level contract between scheduler core, arch code, signals, MM, cgroups, tracing, BPF, and many optional kernel features.
Key symbols: task state macros (`TASK_*`, `set_current_state()`, `set_special_state()`), scheduling time/accounting structs (`sched_entity`, `sched_rt_entity`, `sched_dl_entity`, `sched_avg`, `sched_statistics`), task flag families (`PF_*`, `PFA_*`), affinity / migration helpers, wakeup / resched helpers, and massive config-shaped `task_struct`.
Integration / risks / study notes: this file is ABI/tooling-relevant because `task_struct` layout, `TASK_COMM_LEN`, offsets, and conditional fields are consumed by tracing/BPF/perf and generated offset code. Study locking and memory-ordering comments carefully; many inline helpers rely on specific scheduler, `pi_lock`, preemption, and wakeup barriers, and config options materially change semantics.
