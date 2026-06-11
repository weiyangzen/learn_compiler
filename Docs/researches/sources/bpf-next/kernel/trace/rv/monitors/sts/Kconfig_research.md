# Research: sources/bpf-next/kernel/trace/rv/monitors/sts/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sts/Kconfig`
Purpose/integration: enables `sts`, checking scheduler/task-switch/IRQ relationships.  
Symbols/config/deps: depends on `RV`, `TRACE_IRQFLAGS`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: it relies on IRQ flag tracepoints and is one of the richer scheduler-context models.
