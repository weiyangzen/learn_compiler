# Research: sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.h`
Purpose/integration: generated DA automaton for `snroc`.  
Symbols/config/deps: states `other_context` and `own_context`; `sched_switch_in` enters own context, `sched_switch_out` leaves it, and `sched_set_state` is only legal while in own context.  
Risks/study notes: initial state is `other_context`, so newly observed tasks are assumed not current until switched in.
