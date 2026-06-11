# Research: sources/bpf-next/kernel/trace/rv/monitors/sco/sco.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sco/sco.c`
Purpose/integration: per-CPU DA monitor for scheduling-context operations; child of `rv_sched`.  
Symbols/config/deps: handlers map `sched_set_state_tp`, `sched_entry_tp`, and `sched_exit_tp` to `sched_set_state_sco`, `schedule_entry_sco`, and `schedule_exit_sco`. Uses generated `sco.h` and DA monitor runtime.  
Risks/study notes: the model only distinguishes thread vs scheduling context, so problems usually mean tracepoint ordering/context surprises rather than deep state explosion.
