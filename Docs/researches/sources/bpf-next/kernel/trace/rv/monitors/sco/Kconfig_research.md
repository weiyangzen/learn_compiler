# Research: sources/bpf-next/kernel/trace/rv/monitors/sco/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sco/Kconfig`
Purpose/integration: enables `sco`, checking that `sched_set_state` happens only in thread context.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: implicit-event tracing means no task ID is reported; the property is per-CPU/context-oriented.
