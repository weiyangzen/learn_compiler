# Research: sources/bpf-next/arch/powerpc/include/asm/tsi108_pci.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/tsi108_pci.h`
Purpose: adds TSI108 PCI-specific register offsets and setup/interrupt helper declarations. Dependencies/integration: builds on `tsi108.h`, device tree nodes, and IRQ descriptors; risk/study note: the register offsets define inbound/outbound window programming, so consumers likely manipulate address translation state directly.
