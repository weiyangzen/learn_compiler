# Research: sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.h`
Purpose/integration: generated DA automaton for `sssw`.  
Symbols/config/deps: states are `runnable`, `signal_wakeup`, `sleepable`, `sleeping`; events cover state changes, switch variants, wakeup, and signal delivery; only `runnable` is final.  
Risks/study notes: many `INVALID_STATE` edges enforce that once genuinely sleeping, almost every event except wakeup is illegal.
