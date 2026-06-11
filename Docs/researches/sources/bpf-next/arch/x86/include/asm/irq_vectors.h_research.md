# Research: sources/bpf-next/arch/x86/include/asm/irq_vectors.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irq_vectors.h`
Defines the x86 IDT/vector layout, reserved system vectors, device interrupt ranges, and `NR_IRQS` sizing rules. This is the numbering contract for APIC/IRQ code; study the fixed vector assignments because many headers in this group reference them symbolically.
