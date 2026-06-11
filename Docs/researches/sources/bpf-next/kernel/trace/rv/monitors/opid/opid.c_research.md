# Research: sources/bpf-next/kernel/trace/rv/monitors/opid/opid.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/opid/opid.c`
Purpose/integration: per-CPU HA monitor validating that `sched_set_need_resched` and `sched_waking` occur with appropriate IRQ/preemption state. Registers under `rv_sched`.  
Symbols/config/deps: `ha_get_env()` samples `irqs_disabled()` and `preempt_count()`; `ha_verify_guards()` enforces IRQ-off for resched and IRQ+preempt-off for waking; handlers emit `sched_need_resched_opid` and `sched_waking_opid`. Uses generated `opid.h` and `rv/ha_monitor.h`.  
Risks/study notes: the preemption check deliberately treats `preempt_count == 1` as effectively enabled because the tracepoint wrapper increments it under `CONFIG_PREEMPTION`; that subtle adjustment is central to interpreting violations.
