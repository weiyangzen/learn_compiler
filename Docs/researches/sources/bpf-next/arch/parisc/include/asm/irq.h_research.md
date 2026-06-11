# Research: sources/bpf-next/arch/parisc/include/asm/irq.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/irq.h`
Defines PA IRQ numbering, CPU/GSC IRQ ranges, canonicalization, and allocation/affinity interfaces. Integration is with irqchip and CPU interrupt code; numbering changes with `CONFIG_GSC`, so consumers must not hard-code global ranges.
