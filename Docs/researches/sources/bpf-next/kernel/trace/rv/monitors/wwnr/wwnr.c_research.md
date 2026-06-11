# Research: sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/wwnr.c`
Purpose/integration: sample per-task DA monitor driven by `sched_switch` and `sched_wakeup`; standalone.  
Symbols/config/deps: `handle_switch()` starts monitoring only after a first interruptible suspension, then emits switch-out/switch-in; `handle_wakeup()` emits wakeup on target task.  
Risks/study notes: because the model is intentionally flawed, this file is more useful for learning DA monitor integration than for scheduler correctness.
