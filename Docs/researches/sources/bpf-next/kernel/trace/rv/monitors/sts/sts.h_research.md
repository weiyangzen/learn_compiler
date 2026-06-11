# Research: sources/bpf-next/kernel/trace/rv/monitors/sts/sts.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sts/sts.h`
Purpose/integration: generated DA automaton for `sts`.  
Symbols/config/deps: states include `can_sched`, `cant_sched`, `disable_to_switch`, `enable_to_exit`, `in_irq`, `scheduling`, `switching`; events are IRQ disable/enable/entry, `sched_switch`, and schedule entry/exit.  
Risks/study notes: the transition table encodes a fairly strict protocol: scheduling starts from `can_sched`, must disable IRQs before switching, and must return through `schedule_exit` from `enable_to_exit`.
