# Research: sources/bpf-next/kernel/trace/rv/monitors/wip/wip.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wip/wip.c`
Purpose/integration: per-CPU sample DA monitor for wakeups while non-preemptive; standalone monitor.  
Symbols/config/deps: hooks `preempt_enable`, `preempt_disable`, and `sched_waking`; events are generated from `wip.h` via DA helpers.  
Risks/study notes: ordering of detach differs from attach but is benign; semantics intentionally demonstrate limitations of preempt trace events.
