# Research: sources/bpf-next/kernel/trace/rv/monitors/snep/snep.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snep/snep.h`
Purpose/integration: generated DA automaton for `snep`.  
Symbols/config/deps: states are `non_scheduling_context` and `scheduling_contex`; entering scheduler moves to scheduling context, where both preempt enable and disable are invalid until `schedule_exit`.  
Risks/study notes: state name has a typo (`contex`) in generated strings/enums; that is harmless internally but user-visible in trace output.
