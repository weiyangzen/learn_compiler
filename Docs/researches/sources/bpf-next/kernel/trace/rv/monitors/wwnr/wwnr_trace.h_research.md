# Research: sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr_trace.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr_trace.h`
Purpose/integration: tracepoint declarations for `wwnr`.  
Symbols/config/deps: defines ID-based `event_wwnr` and `error_wwnr`; comment notes the ID is the task pid.  
Risks/study notes: this is part of the monitor’s didactic value, since reactor tests can key on task IDs.
