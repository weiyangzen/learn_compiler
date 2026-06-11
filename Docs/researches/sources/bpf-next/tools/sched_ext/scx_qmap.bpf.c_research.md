# Research: sources/bpf-next/tools/sched_ext/scx_qmap.bpf.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_qmap.bpf.c`
A feature-heavy demo scheduler built around five BPF FIFO queues chosen by task weight, with optional direct-local dispatch, high-priority boosting, low-priority delayed reenq, CPU performance targeting, core-sched ordering, debug dumping, cgroup message hooks, timers, and sub-scheduler attach/detach support. Important symbols include queue maps plus `queue_arr`, per-task `task_ctx`, per-CPU `cpu_ctx`, DSQ IDs (`SHARED_DSQ`, `HIGHPRI_DSQ`, `LOWPRI_DSQ`), core-sched sequence arrays, many counters, and rodata knobs for error injection and stress modes. It integrates nearly every shared compat/helper layer: direct dispatch, generic reenq compat, event dumping, CPU perf kfuncs, cpumasks, timers, and exit reporting. Risks are correspondingly broad: queue-map semantics cause stranded-task races documented in comments, behavior changes heavily with rodata flags, and many code paths exist specifically to stress or expose kernel/sched_ext edge cases rather than provide clean scheduling policy.
