# Research: sources/bpf-next/kernel/trace/rv/monitors/sco/sco.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco.h`
Purpose/integration: generated DA automaton for `sco`.  
Symbols/config/deps: states are `thread_context` and `scheduling_context`; entering scheduler transitions to scheduling context, `sched_set_state` is invalid there, and `schedule_exit` is invalid from thread context.  
Risks/study notes: only `thread_context` is final, matching the intended quiescent state.
