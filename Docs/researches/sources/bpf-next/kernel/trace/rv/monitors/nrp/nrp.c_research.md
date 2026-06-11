# Research: sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/nrp.c`
Purpose/integration: per-task DA monitor for `need_resched`-driven preemption semantics; registers under `rv_sched`.  
Symbols/config/deps: handlers watch generic IRQ entry, optional x86 APIC vector tracepoints, `sched_set_need_resched_tp`, and `sched_entry_tp`; `handle_sched_need_resched()` always starts in `preempt_irq_nrp` for model simplification. Uses generated `nrp.h` and `rv/da_monitor.h`.  
Risks/study notes: x86 gets richer vector coverage than other architectures; the comment admits the model intentionally simplifies actual state by collapsing resched/preempt IRQ starts, so mismatches near nested IRQ paths are the place to study first.
