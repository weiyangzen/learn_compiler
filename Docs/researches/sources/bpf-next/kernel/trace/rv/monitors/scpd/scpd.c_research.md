# Research: sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.c`
Purpose/integration: per-CPU DA monitor for schedule/preemption-disable ordering; child of `rv_sched`.  
Symbols/config/deps: listens to `preempt_disable`, `preempt_enable`, `sched_entry_tp`, and `sched_exit_tp`; translates them into generated `scpd` events.  
Risks/study notes: schedule entry/exit are accepted only while the automaton believes scheduling is allowed, so false positives would likely come from missing/disabled preempt tracepoints.
