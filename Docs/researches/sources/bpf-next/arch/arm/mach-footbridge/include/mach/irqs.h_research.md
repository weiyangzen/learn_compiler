# Research: sources/bpf-next/arch/arm/mach-footbridge/include/mach/irqs.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/irqs.h`
- Purpose: IRQ numbering and mask definitions for FootBridge and ISA interrupt sources.
- Important symbols: `_ISA_IRQ`, `_DC21285_IRQ`, named IRQs like `IRQ_TIMER1`, `IRQ_PCI`, mask bits `IRQ_MASK_*`, NetWinder aliases, `irq_canonicalize`.
- Dependencies/integration/risk: all IRQ chip code relies on this numbering; note mismatch between `NR_DC21285_IRQS` and named list extending to index 19, worth careful study when auditing IRQ ranges.
