# Research: sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.h`
Purpose/integration: generated DA automaton for `wwnr`.  
Symbols/config/deps: states are `not_running` and `running`; `wakeup` is only legal in `not_running`, and `switch_in` only from `not_running`.  
Risks/study notes: the deliberate “broken” behavior is visible in the transition table and should trigger reactors for testing.
