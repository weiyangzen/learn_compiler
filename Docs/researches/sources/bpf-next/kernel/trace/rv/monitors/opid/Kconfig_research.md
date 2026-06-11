# Research: sources/bpf-next/kernel/trace/rv/monitors/opid/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/opid/Kconfig`
Purpose/integration: enables `opid`, a scheduler monitor checking that selected operations happen with interrupts and preemption disabled.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `HA_MON_EVENTS_IMPLICIT`, meaning hybrid-automaton tracing without an explicit object ID.  
Risks/study notes: its semantics are tied to tracepoint execution context rather than task IDs, so it is intentionally per-CPU/global-context flavored.
