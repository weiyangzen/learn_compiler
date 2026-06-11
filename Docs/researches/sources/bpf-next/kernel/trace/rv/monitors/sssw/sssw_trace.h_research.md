# Research: sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw_trace.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw_trace.h`
Purpose/integration: tracepoint declarations for `sssw`.  
Symbols/config/deps: defines ID-based `event_sssw` and `error_sssw`.  
Risks/study notes: trace IDs are important because semantics are per-task, not per-CPU.
