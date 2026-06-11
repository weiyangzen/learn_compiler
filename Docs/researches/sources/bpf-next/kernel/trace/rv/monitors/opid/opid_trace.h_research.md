# Research: sources/bpf-next/kernel/trace/rv/monitors/opid/opid_trace.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid_trace.h`
Purpose/integration: declares trace events for `opid` in `rv_trace.h`.  
Symbols/config/deps: defines `event_opid`, `error_opid`, and `error_env_opid` using implicit HA/DA event classes under `CONFIG_RV_MON_OPID`.  
Risks/study notes: no object ID is logged, consistent with per-CPU implicit monitoring.
