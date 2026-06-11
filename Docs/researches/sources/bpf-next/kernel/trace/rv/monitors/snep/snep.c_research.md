# Research: sources/bpf-next/kernel/trace/rv/monitors/snep/snep.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snep/snep.c`
Purpose/integration: per-CPU DA monitor for “schedule does not enable preempt”; child of `rv_sched`.  
Symbols/config/deps: handlers observe preempt disable/enable plus scheduler enter/exit and map them to generated `snep` events.  
Risks/study notes: because both preempt transitions use `da_handle_start_event()`, the model tolerates monitor start from observed control-flow edges rather than requiring prior history.
