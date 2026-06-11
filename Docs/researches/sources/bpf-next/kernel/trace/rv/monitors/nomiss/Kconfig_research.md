# Research: sources/bpf-next/kernel/trace/rv/monitors/nomiss/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/Kconfig`
Purpose/integration: enables the `nomiss` deadline monitor as part of the deadline monitor collection.  
Symbols/config/deps: depends on `RV`, `HAVE_SYSCALL_TRACEPOINTS`, and `RV_MON_DEADLINE`; defaults `y`; selects `HA_MON_EVENTS_ID`, so it emits hybrid-automaton trace events keyed by object ID.  
Risks/study notes: the help text defines its semantic scope: deadline entities must complete before deadline, with documentation in `monitor_deadline.rst`; buildability is gated by syscall tracepoint availability.
