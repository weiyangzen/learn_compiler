# Research: sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/scpd/scpd.h`
Purpose/integration: generated DA automaton for `scpd`.  
Symbols/config/deps: states `cant_sched` and `can_sched`; `preempt_disable` moves into `can_sched`, `preempt_enable` returns to `cant_sched`, and schedule entry/exit are only legal in `can_sched`.  
Risks/study notes: initial state is `cant_sched`, so monitors only permit scheduling after an observed disable transition.
