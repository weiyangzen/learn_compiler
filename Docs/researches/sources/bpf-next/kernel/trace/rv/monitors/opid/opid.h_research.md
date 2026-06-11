# Research: sources/bpf-next/kernel/trace/rv/monitors/opid/opid.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid.h`
Purpose/integration: generated HA automaton for `opid`.  
Symbols/config/deps: single state `any`; events `sched_need_resched` and `sched_waking`; envs `irq_off` and `preempt_off`; transition table self-loops on all events, so behavior is enforced entirely by guard checks, not state progression.  
Risks/study notes: because there is only one final state, all violations come from env guard failure, which simplifies trace interpretation.
