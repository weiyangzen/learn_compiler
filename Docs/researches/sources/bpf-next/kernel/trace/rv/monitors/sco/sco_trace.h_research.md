# Research: sources/bpf-next/kernel/trace/rv/monitors/sco/sco_trace.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco_trace.h`
Purpose/integration: declares trace events for `sco`.  
Symbols/config/deps: defines `event_sco` and `error_sco` via implicit DA event classes under `CONFIG_RV_MON_SCO`.  
Risks/study notes: event payload omits IDs by design.
