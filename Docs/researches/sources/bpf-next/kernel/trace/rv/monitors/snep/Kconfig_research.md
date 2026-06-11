# Research: sources/bpf-next/kernel/trace/rv/monitors/snep/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snep/Kconfig`
Purpose/integration: enables `snep`, checking that `schedule()` does not enable preemption.  
Symbols/config/deps: depends on `RV`, `TRACE_PREEMPT_TOGGLE`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: sibling to `scpd`, but checking the inverse relationship around scheduling context.
