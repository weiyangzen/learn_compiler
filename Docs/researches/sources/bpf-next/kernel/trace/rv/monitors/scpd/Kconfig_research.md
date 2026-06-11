# Research: sources/bpf-next/kernel/trace/rv/monitors/scpd/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/Kconfig`
Purpose/integration: enables `scpd`, which checks that `schedule()` is called with preemption disabled.  
Symbols/config/deps: depends on `RV`, `TRACE_PREEMPT_TOGGLE`, and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_IMPLICIT`.  
Risks/study notes: availability depends on preempt toggle tracepoints, so build/runtime coverage changes with kernel config.
