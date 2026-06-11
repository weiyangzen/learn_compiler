# Research: sources/bpf-next/kernel/trace/rv/monitors/wip/wip.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wip/wip.h`
Purpose/integration: generated DA automaton for `wip`.  
Symbols/config/deps: states `preemptive` and `non_preemptive`; only `sched_waking` in `non_preemptive` is legal, and waking in `preemptive` is an invalid transition by construction.  
Risks/study notes: as sample code, the property is intentionally simple and illustrative.
