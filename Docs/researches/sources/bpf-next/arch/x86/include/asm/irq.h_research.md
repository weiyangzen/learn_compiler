# Research: sources/bpf-next/arch/x86/include/asm/irq.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irq.h`
Declares core x86 IRQ entry integration points, canonicalization (`irq 2 -> 9`), irqstack init, backtrace triggering, platform IPI callback, and generic IRQ dispatch hooks. It is a small but central bridge between low-level vector entry and generic IRQ handling.
