# Research: sources/bpf-next/kernel/trace/rv/monitors/sched/sched.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sched/sched.h`
Purpose/integration: forward declaration for the scheduler monitor container.  
Symbols/config/deps: exports `extern struct rv_monitor rv_sched;`.  
Risks/study notes: header is minimal but required by every scheduler child monitor.
