# Research: sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/snroc/snroc.c`
Purpose/integration: per-task DA monitor for “set non runnable on own context”; child of `rv_sched`.  
Symbols/config/deps: `handle_sched_set_state()` emits event on the target task; `handle_sched_switch()` starts `prev` with switch-out and advances `next` with switch-in. Uses generated `snroc.h`.  
Risks/study notes: this monitor’s correctness depends on task association, not CPU context; races around context switches are delegated to the DA runtime retry logic.
