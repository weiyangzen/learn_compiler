# Research: sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.h`
Purpose/integration: generated DA automaton for `nrp`.  
Symbols/config/deps: states are `preempt_irq`, `any_thread_running`, `nested_preempt`, `rescheduling`; events are `irq_entry`, `sched_need_resched`, `schedule_entry`, `schedule_entry_preempt`; only `any_thread_running` is final.  
Risks/study notes: `INVALID_STATE` on `schedule_entry_preempt` from `any_thread_running` encodes the core violation: preemptive scheduling without prior resched signaling.
