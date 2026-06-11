# Research: sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp_trace.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp_trace.h`
Purpose/integration: adds `nrp` DA tracepoints to `rv_trace.h`.  
Symbols/config/deps: defines `event_nrp` and `error_nrp` via ID-carrying DA event classes under `CONFIG_RV_MON_NRP`.  
Risks/study notes: tracepoint naming is stable user/kernel interface surface for RV diagnostics.
