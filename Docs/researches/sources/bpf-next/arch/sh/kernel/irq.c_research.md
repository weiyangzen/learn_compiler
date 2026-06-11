# Research: sources/bpf-next/arch/sh/kernel/irq.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/irq.c`
- Purpose: core IRQ entry/dispatch, `/proc/interrupts` arch lines, IRQ-stack/softirq-stack handling, hotplug IRQ migration, and `init_IRQ()`.
- Integration: `do_IRQ()` enters generic IRQ accounting, demuxes via `irq_lookup()/irq_demux()`, dispatches, then exits; optional `CONFIG_IRQSTACKS` switches to per-CPU hardirq/softirq stacks via inline assembly. Risk/study: stack-switch code is low-level and register-sensitive; hotplug migration forces affinity when masks no longer match online CPUs.
