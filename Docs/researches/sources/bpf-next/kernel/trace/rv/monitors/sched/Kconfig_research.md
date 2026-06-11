# Research: sources/bpf-next/kernel/trace/rv/monitors/sched/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sched/Kconfig`
Purpose/integration: defines the `sched` container monitor for scheduler-specification monitors.  
Symbols/config/deps: depends on `RV` and `RV_PER_TASK_MONITORS >= 3`; no defaults or selected event classes.  
Risks/study notes: slot requirement is higher than `rtapp`, reflecting multiple per-task scheduler monitors.
