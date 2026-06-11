# Research: sources/bpf-next/kernel/trace/rv/monitors/snroc/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/Kconfig`
Purpose/integration: enables `snroc`, checking that `sched_set_state` happens only in the target task’s own context.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y`; selects `DA_MON_EVENTS_ID` for per-task event IDs.  
Risks/study notes: task-context ownership is the core invariant; violations likely surface scheduler misuse or tracepoint misuse.
