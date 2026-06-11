# Research: sources/bpf-next/kernel/trace/rv/monitors/sssw/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/Kconfig`
Purpose/integration: enables `sssw`, checking that sleepable state changes lead to sleeping and that sleeping tasks require wakeup.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_ID`.  
Risks/study notes: this property is broader than plain sleep/wake ordering because it also models yields, preemption, signal wakeups, and RT lock waits.
