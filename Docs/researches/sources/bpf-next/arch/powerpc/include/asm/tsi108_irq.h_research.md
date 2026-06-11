# Research: sources/bpf-next/arch/powerpc/include/asm/tsi108_irq.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/tsi108_irq.h`
Purpose: enumerates TSI108 interrupt vectors, PCI INTA-D demux IRQs, and related controller constants. Dependencies/integration: pure numeric binding layer for board/platform IRQ setup; risk/study note: vector numbering and `TSI108_MAX_VECTORS` are hardware-facing and must stay synchronized with dispatch tables and MPIC wiring.
