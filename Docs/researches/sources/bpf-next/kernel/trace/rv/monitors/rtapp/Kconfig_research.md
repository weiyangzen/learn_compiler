# Research: sources/bpf-next/kernel/trace/rv/monitors/rtapp/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/rtapp/Kconfig`
Purpose/integration: defines the `rtapp` monitor container for real-time application checks.  
Symbols/config/deps: depends on `RV` and `RV_PER_TASK_MONITORS >= 2`; no default, no event-class selection, because it is a grouping container rather than a concrete monitor.  
Risks/study notes: task monitor slot pressure matters here because child monitors are per-task.
