# Research: sources/bpf-next/kernel/trace/rv/monitors/sts/sts.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sts/sts.c`
Purpose/integration: per-CPU DA monitor for “schedule implies task switch” and related IRQ/disable sequencing; child of `rv_sched`.  
Symbols/config/deps: handlers watch IRQ enable/disable, generic IRQ entry, optional x86 APIC vector IRQs, `sched_switch`, and schedule entry/exit. Uses generated `sts.h`.  
Risks/study notes: architecture coverage differs as in `nrp`; the model assumes scheduler activity and switches stay tightly coupled, so spurious or missing tracepoints around IRQ boundaries would be the first debugging target.
