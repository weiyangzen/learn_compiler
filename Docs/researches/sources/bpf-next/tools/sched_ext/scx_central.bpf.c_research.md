# Research: sources/bpf-next/tools/sched_ext/scx_central.bpf.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_central.bpf.c`
Implements a demo central-CPU FIFO scheduler where one CPU makes scheduling decisions for all CPUs. Core mechanisms are the `central_q` PID queue, per-CPU resizable arrays `cpu_gimme_task` and `cpu_started_at`, a fallback DSQ, and a periodic `bpf_timer` that enforces preemption/tickless progress. It depends heavily on `common.bpf.h` helpers, DSQ operations, timers, cpumasks, and exit reporting; userspace supplies `central_cpu`, `nr_cpu_ids`, and `slice_ns`. Risks/study notes: queueing is PID-based so lost-task races are explicit, timer pinning is optional on older kernels, and global scheduling through one CPU is intentionally contention-heavy and demonstrative rather than production-oriented.
