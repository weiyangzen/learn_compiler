# Research: sources/bpf-next/arch/arm/include/asm/mach/irq.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/mach/irq.h`
Purpose: machine-level IRQ helper declarations. It exposes FIQ init/listing hooks and the compatibility macro `do_bad_IRQ(desc)` wrapping `handle_bad_irq()` under the descriptor lock. Integration role is platform IRQ-controller support. Risks/study: macro preserves older caller style but is explicit internal migration scaffolding.
