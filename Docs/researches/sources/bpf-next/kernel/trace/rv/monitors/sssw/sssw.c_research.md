# Research: sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sssw/sssw.c`
Purpose/integration: per-task DA monitor for set-state/sleep/switch/wakeup interactions; child of `rv_sched`.  
Symbols/config/deps: `handle_sched_set_state()` distinguishes runnable vs sleepable, `handle_sched_switch()` separates preempt/yield/blocking/suspend cases based on `preempt` and `prev_state`, `handle_sched_wakeup()` starts from wakeup, and `handle_signal_deliver()` models signal-driven runnable transitions.  
Risks/study notes: `TASK_RTLOCK_WAIT` gets special treatment as a racy blocking case; this is a useful clue for interpreting odd scheduler trace sequences.
