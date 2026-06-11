# Research: sources/bpf-next/kernel/trace/rv/monitors/stall/stall.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/stall/stall.h`
Purpose/integration: generated HA automaton for `stall`.  
Symbols/config/deps: states `dequeued`, `enqueued`, `running`; events are `sched_switch_in`, `sched_switch_preempt`, `sched_switch_wait`, `sched_wakeup`; env is just `clk`.  
Risks/study notes: `env_max_stored_stall = env_max_stall` is slightly unusual naming but valid; only `dequeued` is final, so persistent runnable/running states are operational, not acceptance-oriented.
